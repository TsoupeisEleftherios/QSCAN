# Permissions and Access QSCAN Needs

QSCAN only ever needs **read access**. It never needs administrator rights on a target, never reads private keys or secret values, and never changes anything on the systems it tests.

This page lists, per coverage layer, exactly what access to arrange with the client before a scan. Send it to the client's IT team together with the scope file.

## Summary

| Layer | Status | Credentials needed | What QSCAN reads |
| --- | --- | --- | --- |
| Network services (TLS, STARTTLS, RDP, SSH) | **Available in v0.1** | **None** | Protocol versions, cipher suites, key exchange groups, certificates, SSH algorithms and host keys, exactly as any client sees them |
| Active Directory and Kerberos | Planned (M7) | One standard domain user, no admin rights | Encryption types, LDAP signing settings, certificate template key settings |
| Linux and Windows host configuration | Planned | One local or domain account, read-only, no sudo or admin | Crypto configuration files, certificate stores (public parts only), installed crypto libraries |
| Cloud key services | Planned | A read-only role | Key type and size metadata, certificate metadata, load balancer TLS policies |
| Passive traffic import | Planned | None, the client supplies captures | Negotiated algorithms from packet captures or Zeek logs |

## 1. Network services (available now)

**No account is needed.** QSCAN connects to each service the same way a browser, mail client or SSH client would, and records what the server offers. It does not log in.

What the client needs to arrange:

- **Network reachability** from the scanner's IP address to every in-scope host on the ports being tested. With the default `standard` port policy that is about 70 well-known TLS, mail, SSH, LDAP, RDP and admin ports. With `all` it is every TCP port.
- **Firewall and IPS allow-listing** of the scanner's IP for the engagement window. Enumeration sends many short TLS and SSH handshakes (typically 60 to 200 per service). An IPS that drops them causes undecided checks, which QSCAN reports as coverage gaps.
- **A heads-up to the SOC**, with the scanner IP, the window and the engagement reference from the scope file.

On the scanner machine, QSCAN runs as the unprivileged `qscan` service account. It uses ordinary TCP connections only: no raw sockets, no root, no special capabilities. Root is needed only to run the installer.

### Rate limits

The scope file controls load on the targets:

```yaml
limits:
  per_host_rps: 10          # new connections per second to one host
  per_host_concurrency: 2   # parallel connections to one host
  global_rps: 50            # new connections per second overall
```

Lower these for fragile systems such as old appliances or OT devices.

## 2. Active Directory and Kerberos (planned)

**A standard domain user account, member of Domain Users only.** No Domain Admin, no delegated rights.

| What | How | Default AD permission that allows it |
| --- | --- | --- |
| Encryption types each account and computer supports (`msDS-SupportedEncryptionTypes`) | LDAP read | Readable by Authenticated Users |
| Whether the KDC still issues RC4 or DES tickets | One Kerberos AS-REQ per encryption type, for the test account itself only | Any account can request its own ticket |
| LDAP signing and channel binding enforcement | Attempting an unsigned LDAP bind with the test account | Any account |
| Certificate template key algorithms and sizes | LDAP read of `CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration` | Readable by Authenticated Users |

Recommended setup for the account:

- A dedicated account such as `svc-qscan`, created for the engagement and disabled afterwards.
- Deny interactive and remote desktop logon.
- Mark it "Account is sensitive and cannot be delegated".
- Set an expiry date at the end of the scope window.

QSCAN never requests service tickets for other accounts and discards ticket cipher text before storing evidence, so no crackable material is collected.

## 3. Host configuration (planned)

### Linux

**A local user with SSH key login, no sudo.** Everything QSCAN reads is world-readable on a default installation:

- `/etc/ssh/sshd_config` and `/etc/ssh/ssh_config`
- `/etc/ssl/openssl.cnf`, `/etc/crypto-policies/` (RHEL family)
- Certificate files in `/etc/ssl/certs`, `/etc/pki`, and Java `cacerts` (public certificates only)
- Web server TLS configuration in `/etc/nginx`, `/etc/apache2` or `/etc/httpd`
- Installed package versions of OpenSSL, OpenSSH, GnuTLS and Java

Private key files are never opened, even if readable.

### Windows

**A local or domain account in the "Remote Management Users" group** (for WinRM). No local administrator rights. QSCAN reads:

- The SChannel protocol and cipher configuration from the registry
- Certificate store metadata (public certificate only, never private keys)
- Installed software versions

The exact read paths will be published with the collector, and any that turn out to need more than standard user rights will be listed here before release.

## 4. Cloud key services (planned)

Read-only roles that expose metadata, never key material or secret values.

| Cloud | Role or permissions |
| --- | --- |
| AWS | `kms:ListKeys`, `kms:ListAliases`, `kms:DescribeKey`, `acm:ListCertificates`, `acm:DescribeCertificate`, `elasticloadbalancing:DescribeLoadBalancers`, `elasticloadbalancing:DescribeListeners`, `elasticloadbalancing:DescribeSSLPolicies` |
| Azure | Built-in role **Key Vault Reader** on the vaults, and **Reader** on the subscriptions |
| Google Cloud | `roles/cloudkms.viewer`, and `roles/compute.viewer` for SSL policies |

## 5. Passive traffic import (planned)

No access to systems at all. The client provides packet captures (pcap) or Zeek `ssl.log` and `ssh.log` files from their own sensors. QSCAN reads only handshake metadata, never payloads.

## How credentials are handled

- The scope file only holds **references** to credentials, for example `env:QSCAN_KRB_TEST_ACCOUNT`. Secrets are never written into the scope file, the database, the evidence store or reports.
- Every authenticated action is written to the hash-chained audit log, like every other connection.
- Authenticated layers run only when the scope file enables them explicitly.

## What QSCAN never needs

- Domain Admin, local administrator or root on any target
- Private keys, passwords of other users, or secret values from key vaults
- Write access to anything on a target
- Software installed on a target (there is no agent)
