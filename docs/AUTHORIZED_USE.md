# Authorized Use

QSCAN is a security assessment tool. Running it against systems you are not authorized to test may be illegal in your jurisdiction.

## Rules of use

1. **Written authorization first.** Only scan systems covered by a signed authorization, such as a statement of work or rules of engagement, from someone entitled to grant it.
2. **A scope file is mandatory.** QSCAN refuses to run without a valid scope file. The scope file records the authorization reference, the hash of the signed document, and the time window. QSCAN refuses to run outside that window.
3. **Exclusions always win.** Anything listed under `exclude` is never contacted, even if it also matches an include rule.
4. **Authenticated checks are opt-in.** Kerberos and Active Directory checks run only when the scope file grants them explicitly, with a dedicated test account.
5. **Demonstrations are safe checks only.** They confirm a weakness with a small number of standard handshakes or requests. QSCAN contains no weaponized exploits, no denial-of-service functions, and never stores crackable material such as Kerberos ticket cipher text or IKE PSK hashes.
6. **The harvest-now-decrypt-later view is educational.** It visualizes exposure windows. It does not decrypt anything.
7. **Everything is logged.** Every connection and action is written to a hash-chained audit log. Reports print the chain head hash.
8. **The lab stays isolated.** The bundled vulnerable lab must never be exposed to a shared or public network.

## Responsibility

The operator is responsible for staying within the authorization and scope. QSCAN's scope enforcement is a safety net, not a substitute for that responsibility.
