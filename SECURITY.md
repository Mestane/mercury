# Security Policy

## Overview

Security is an integral part of Mercury's development lifecycle.

Mercury is designed to handle commerce-related business operations,
including orders, payments, inventory, and identity management.

The project aims to incorporate secure development practices,
controlled access, data protection, and responsible vulnerability
management throughout its evolution.

## Supported Versions

Mercury is currently in active development and has not reached
its first stable release.

| Version | Security Support |
| --- | --- |
| `main` | Best-effort security maintenance |
| Development snapshots | Not independently supported |
| Stable releases | Not yet available |

Until the first stable release, security fixes will primarily
target the `main` branch.

A formal version support policy will be established when stable
releases become available.

## Reporting a Vulnerability

Please report suspected security vulnerabilities privately.

Use GitHub Private Vulnerability Reporting when it is available
for the repository.

To submit a private report:

1. Navigate to the repository on GitHub.
2. Open the Security or Security and quality tab.
3. Locate the security advisories section.
4. Select the private vulnerability reporting option.
5. Provide the relevant vulnerability details.

If private vulnerability reporting is unavailable, request a
private contact method from the maintainers without disclosing
any vulnerability details publicly.

Do not disclose unresolved vulnerabilities through public issues,
pull requests, discussions, or other public communication channels.

## Reporting Guidelines

A vulnerability report should include, where applicable:

- A clear description of the vulnerability.
- The affected component or module.
- The affected version or commit hash.
- Steps to reproduce the issue in an authorized environment.
- Relevant configuration and environmental conditions.
- The expected and actual behavior.
- The potential security impact.
- A minimal proof of concept, when appropriate.
- Suggested remediation, if available.

Remove credentials, access tokens, private keys, and sensitive
personal information from all submitted reports.

## Vulnerability Handling

Reported vulnerabilities will be evaluated through the following
process:

1. Initial review and acknowledgment.
2. Vulnerability reproduction and validation.
3. Severity and impact assessment.
4. Remediation development.
5. Security and regression testing.
6. Publication of the appropriate fix.
7. Coordinated disclosure, when applicable.

Severity assessments may consider CVSS, exploitability, affected
business capabilities, data sensitivity, and operational impact.

Response and remediation timelines depend on the severity,
complexity, and available maintenance resources.

Mercury does not currently guarantee a formal security response
or remediation service-level agreement.

## Responsible Disclosure

Security researchers are encouraged to follow responsible and
coordinated disclosure practices.

When investigating vulnerabilities:

- Test only environments you own or are authorized to assess.
- Avoid accessing or modifying data without authorization.
- Avoid disrupting services or affecting other users.
- Do not retain or distribute sensitive information.
- Allow a reasonable opportunity for remediation before public
  disclosure.

Public disclosure should be coordinated with the maintainers
whenever possible.

## Secure Development Practices

Mercury aims to incorporate the following security practices as
the corresponding application capabilities are introduced:

- Secure configuration and secret management.
- Authentication and authorization.
- Least-privilege access control.
- Input validation and output handling.
- Parameterized database queries.
- Protection against common OWASP security risks.
- Secure payment integration and webhook verification.
- Sensitive data protection.
- Dependency vulnerability monitoring.
- Security-focused code review.
- Automated security and regression testing.
- Security-relevant audit logging.
- Secure container and infrastructure configuration.

Security controls will be implemented and verified incrementally
throughout the project lifecycle.

## Dependency Security

Third-party dependencies should be maintained with consideration
for known vulnerabilities and compatibility requirements.

Dependency updates should be reviewed, tested, and introduced
through the established development workflow.

Automated vulnerability scanning and dependency update tooling
will be introduced as the continuous integration infrastructure
evolves.

## Secret Management

Secrets must never be committed to version control.

This includes:

- Database credentials.
- API keys.
- Access and refresh tokens.
- Private cryptographic keys.
- Payment provider credentials.
- Production configuration secrets.
- Sensitive customer information.

Local development secrets must remain in ignored configuration
files or environment variables.

If a secret is accidentally exposed, it must be treated as
compromised and rotated or revoked promptly.

Removing a secret from the latest commit does not invalidate
previously exposed credentials.

## Security Advisories

Confirmed vulnerabilities may be documented through GitHub
Security Advisories when appropriate.

Public advisories may include:

- Affected versions.
- Vulnerability severity.
- Security impact.
- Available fixes.
- Recommended mitigations.
- CVE identifiers, when assigned.

## Security Policy Updates

This policy will evolve alongside Mercury's architecture,
release lifecycle, and operational requirements.
