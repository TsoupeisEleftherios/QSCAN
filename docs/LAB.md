# QSCAN Vulnerable Lab

Design version 0.2 (pre-build).

> **Warning.** The lab is deliberately insecure. It runs on an isolated Docker network with no internet egress. Never publish its ports or run it on a shared network.

The lab has a known-good twin for each weak service, because precision cannot be measured where everything is broken. It also has services that exist only to prove completeness: TLS and SSH on non-standard ports, and a service that misbehaves on purpose.

## Services

| Service | Built from | Deliberate weaknesses | Role in tests |
| --- | --- | --- | --- |
| `tls-legacy` | nginx on OpenSSL 1.0.2u, built with SSLv3 and weak ciphers enabled | SSLv3 to TLS 1.1, RC4, 3DES, export suites, RSA-1024 leaf signed with SHA-1 | Classical FAILs |
| `tls-hybrid-misconfig` | nginx on OpenSSL 3.5 | X25519MLKEM768 supported but X25519 preferred, TLS 1.2 still on, RSA-2048 leaf | The subtle PQ misconfiguration |
| `tls-good` | nginx on OpenSSL 3.5 | None: TLS 1.3 only, hybrid preferred, ECDSA P-384 | True negatives, COMPLIANT side of controls |
| `tls-altport` | Same as `tls-hybrid-misconfig`, listening on 8443 | Same | Proves service detection finds TLS off standard ports |
| `tls-flaky` | `tls-legacy` behind Toxiproxy | Drops, delays and truncates on a schedule | Proves faults become gaps, never PASS |
| `mail` | Postfix and Dovecot | STARTTLS on SMTP, IMAP, POP3 with TLS 1.0 allowed, plaintext auth offered | STARTTLS paths |
| `ssh-weak` | Pinned pre-10 OpenSSH, legacy algorithms forced on | diffie-hellman-group1-sha1, ssh-rsa SHA-1 signatures, CBC ciphers | SSH FAILs |
| `ssh-good` | Current OpenSSH defaults | None: mlkem768x25519-sha256, Ed25519 host key | True negatives |
| `ssh-altport` | `ssh-weak` on port 2222 | Same | Non-standard port detection |
| `pki-ca` | Static lab CA hierarchy and HTTP CRL | SHA-1 root with 25-year validity, one expired intermediate | PKI checks |
| `samba-ad` | Samba AD DC, domain `lab.qscan.local` | RC4 enabled on KDC, unsigned LDAP binds allowed, test account, canary SPN, ADCS template objects | Kerberos plugin |
| `ike-weak` | strongSwan | IKEv1 and IKEv2 with 3DES, SHA-1, modp1024 | IKE FAILs |
| `ike-good` | strongSwan 6 | AES-256-GCM, ecp384 plus ML-KEM-768 additional key exchange | True negatives |
| `rdp` (optional) | xrdp | TLS 1.0 allowed | RDP path, off by default for image size |

### ADCS limitation

Samba cannot run Active Directory Certificate Services. The lab imports certificate template objects into Samba's LDAP so the plugin's read path is tested for real. Validating against an actual Windows CA needs an optional Windows Server evaluation VM, documented but not part of CI. The report states this coverage limit when ADCS checks are run.

## Network

- Docker network `qscan-lab`, `internal: true`, fixed subnet `172.30.0.0/24`, fixed IP per service.
- `lab/scope.lab.yaml` covers exactly that subnet and nothing else.
- The lab compose file is separate from the product compose file, and its services carry a `qscan.lab=true` label that `qscan doctor` reports if seen outside a lab engagement.

## Determinism

- Lab key material is committed. Every certificate subject reads "QSCAN LAB ONLY, DO NOT TRUST".
- Certificate validity dates are fixed. Tests run with a frozen clock so expiry checks never drift.
- Every image is pinned by digest. The slow legacy OpenSSL build is published once as a pinned image rather than rebuilt in every CI run.

## Two kinds of expected output

| File | Written by | Used for |
| --- | --- | --- |
| `lab/ground-truth.yaml` | A human, from the lab configs, never from scanner output | Precision and recall, expected coverage matrix size, expected verdicts per control |
| `tests/golden/lab_scan.json` | The scanner, normalized (sorted, timestamps and UUIDs stripped) | Byte-for-byte regression check. Regenerated only by an explicit command, and the diff needs reviewer approval. |

Ground truth catches wrong answers. Golden files catch unintended change in right answers. Example: [examples/ground-truth.example.yaml](../examples/ground-truth.example.yaml).
