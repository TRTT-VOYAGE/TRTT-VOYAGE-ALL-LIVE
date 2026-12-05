# Security Policy — TRTT Voyage

## Scope
This policy covers this repository's source and documented workflows. It does not certify the security of Blogger, Telegram, hosting providers, affiliate networks, analytics platforms, connected accounts or deployed copies.

## Reporting
Do not publish exploit details, credentials, personal data or sensitive logs in public issues or pull requests. Use GitHub private vulnerability reporting if enabled; otherwise contact the Owner through an established private channel and confirm a secure reporting route before sending technical details. No response-time guarantee is made.

Include the affected path and commit, impact, safe reproduction steps using test data, and a suggested mitigation when available.

## Credential handling
Never commit passwords, refresh tokens, API keys, bot tokens or private account identifiers. Public affiliate tracking markers and public partner URLs are not secrets. If a credential is exposed, revoke or rotate it at the issuing service immediately; deleting it from the latest commit does not invalidate it or remove historical copies.

## Publishing and third-party systems
Do not test or modify production websites, Blogger, Telegram, affiliate dashboards or hosting accounts without explicit authorization. A successful GitHub check is not production security evidence.

## Verification boundary
This policy does not prove that secret scanning, push protection, Dependabot alerts, branch protection, 2FA, collaborator review, historical secret scans or deployment controls are enabled. Verify each separately.
