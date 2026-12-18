# Security Policy

## Supported versions

Security fixes are intended for the latest version on the default branch. No separate long-term support versions are currently declared.

## Reporting a vulnerability

Please do not report security vulnerabilities in public issues. Use GitHub's **Report a vulnerability** feature (private vulnerability reporting) on this repository if it is enabled. If it is not enabled, contact the repository owner privately through a verified contact method listed on the owner's GitHub profile.

Include a clear description, affected component, impact, and safe reproduction steps. Do not include real customer data or exploit a live production system.

## Secrets and incident response

If a secret is exposed, revoke or rotate it immediately at its issuing provider. Removing a secret from the latest commit is not sufficient because it may remain in Git history, forks, caches, or logs. Review access logs and affected systems as appropriate.
