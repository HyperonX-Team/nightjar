# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems. Report them privately
through GitHub's [Security → Report a vulnerability](../../security/advisories/new)
form.

Include reproduction steps, the affected version, and the impact you believe it has.

## Threat model

Nightjar is a covert personal-safety app. Its known platform limits are stated
plainly in the README and in [`docs/THREAT-MODEL.md`](docs/THREAT-MODEL.md), and its
verification status is in [`docs/VERIFICATION.md`](docs/VERIFICATION.md).

The app does not claim to be undetectable and is not built to resist a forensic
adversary. Reports that rely on a rooted device, on disabling the OS privacy
indicators, or on the documented sharing-link model (a 192-bit capability URL
readable by anyone who holds it) are out of scope.

## Handling of data

- Incident data expires after 24 hours via Firestore TTL and a Storage lifecycle rule.
- The contact page is protected only by its capability token; treat the link as the
  secret.
- If you find a way to read an incident you do not hold the link for, or to extend its
  lifetime beyond the documented expiry, that is a security issue — report it privately.
