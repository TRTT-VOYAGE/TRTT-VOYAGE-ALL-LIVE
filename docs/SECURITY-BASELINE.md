# Website and Publishing Security Baseline

- Keep Blogger, Telegram, hosting, analytics and affiliate account credentials in approved secret stores, never in source or logs.
- Distinguish public affiliate markers/URLs from private authentication credentials.
- Validate content and external input before rendering; avoid unsafe HTML injection and untrusted script execution.
- Review third-party embeds, scripts, fonts, images, redirects and external links.
- Use feature branches and PRs; back up theme/content before any approved production change.
- Treat production publishing, domain/DNS, routing, billing and credential changes as separately authorized operations.
- Keep personal data and private account information out of public content and test fixtures.
- Run relevant link, build, accessibility and security checks; label checks that were not run as NOT TESTED.

Owner-side controls such as branch protection, secret scanning, push protection, Dependabot, 2FA and collaborator access are NOT VERIFIED by this document. Production runtime and historical secret scans are also NOT TESTED.
