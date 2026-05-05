# Security Policy

This policy applies to every repository under the `OpenSatchelOfficial`
GitHub organization unless a specific repository's `SECURITY.md`
overrides it.

## Reporting a vulnerability

**Do not open a public issue.** Security reports must stay private until
a fix ships.

1. Email **security@opensatchel.dev** with:
   - A description of the vulnerability and its impact.
   - Steps to reproduce, including any test fixture (PDF, file, etc).
   - The version (or commit SHA) you tested against.
2. You will receive an acknowledgement within **72 hours**.
3. We will provide a fix timeline within **7 calendar days** of triage.
4. Critical vulnerabilities (remote code execution, data exfiltration,
   signature bypass) are targeted for a patch within **14 calendar
   days**. Non-critical issues are scheduled for the next release.
5. Once the fix ships, we will credit you in the release notes — unless
   you prefer to remain anonymous.

## Supported versions

Only the latest release of each repository receives security fixes. We
do not back-port patches to older minor versions.

## Disclosure policy

We follow coordinated disclosure:

- Reporters may publish details **90 days** after the initial report,
  or once a fix is released — whichever comes first.
- We will not pursue legal action against researchers acting in good
  faith under this policy.
- We ask that you do not access, modify, or delete data belonging to
  other users during testing.

## Scope

The following are in scope for security reports:

- The Open Satchel desktop application and its underlying engine.
- Cryptographic operations: encryption (AES-256), signing (RSA/ECDSA),
  PKCS#11 hardware-token integration, LTV embedding.
- Test infrastructure that ships in the repository.

Out of scope:

- Third-party dependencies with their own security policies (pdfjs,
  pdf-lib, Tesseract.js, Fabric.js, lopdf, etc.). Report those upstream;
  we will update our pinned version once a fix is available.
- The marketing site or documentation content.
- Denial-of-service via malformed inputs that cause high CPU or memory
  usage but no code execution — these are tracked as bugs, not security
  issues.

## PGP key

A signing key for security advisories will be published here once
release signing infrastructure is in place. Until then, security
correspondence travels over standard TLS-secured email.
