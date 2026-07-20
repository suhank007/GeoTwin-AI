# Security Policy

## Project Status

GeoTwin AI is an early-stage prototype. There is no production deployment, no customer data, and no live public instance handling real information at this time. This policy describes how security will be handled as the project matures, and how to report a concern today.

> [!IMPORTANT]
> No formal security audit, penetration test, or certification (SOC 2, ISO 27001, etc.) has been performed. None is claimed. This section will be updated truthfully as that changes — not before.

## Table of Contents

- [Reporting a Vulnerability](#reporting-a-vulnerability)
- [Supported Versions](#supported-versions)
- [Security Principles Guiding Development](#security-principles-guiding-development)
- [Data Handling](#data-handling)
- [Disclosure Process](#disclosure-process)

## Reporting a Vulnerability

If you discover a security issue in this repository or its documentation (for example, a leaked secret, an insecure default, or a misleading security claim), please report it privately rather than opening a public issue.

Use the contact details in the [README](README.md#contact) and include:

- A description of the issue and its potential impact
- Steps to reproduce, if applicable
- Any suggested remediation

Reports will be acknowledged as quickly as possible. Given the current single-founder stage, response time is best-effort rather than SLA-backed.

## Supported Versions

The project does not yet have tagged releases or a versioning policy. Until a v1.0 is cut, only the `main` branch is maintained.

## Security Principles Guiding Development

These are commitments for how the platform will be built, not claims about what already exists:

- **No secrets in source control** — API keys, credentials, and tokens are kept in environment variables and excluded via `.gitignore`, never committed.
- **Least-privilege data access** — as real integrations are added, each service will request only the data and permissions it needs.
- **Encryption in transit** — all network communication in deployed environments will use TLS.
- **No real data in demos** — public demos and screenshots use synthetic or public/open data sources only (see [`docs/faq.md`](docs/faq.md)).

## Data Handling

GeoTwin AI does not currently collect, store, or process any customer or personal data, because there are no customers or production users yet. When that changes, this document will be updated with a concrete data handling and retention policy before any real data is processed — not retroactively.

## Disclosure Process

1. Report received privately.
2. Issue triaged and, if valid, a fix scoped.
3. Fix developed and verified.
4. Public disclosure (if applicable) coordinated with the reporter, credited unless anonymity is requested.

Thank you for helping keep this project honest and safe from day one.
