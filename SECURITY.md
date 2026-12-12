# Security Policy — NineTon9 Community

## Current status and supported versions

This repository is a software engineering template with no application releases or defined support window. No version is currently designated as security-supported. Adopting projects must publish their supported versions, update policy, and verified private reporting route before release.

## Report a vulnerability privately

Do not disclose vulnerabilities, exploit details, credentials, or sensitive logs in public issues, discussions, or pull requests.

1. In the affected GitHub repository, open the **Security** tab and look for **Report a vulnerability**. If present, use that private reporting flow.
2. Private vulnerability reporting may not be enabled. If the option is absent, use only a verified private security channel explicitly published by that project's maintainers.
3. This template has no designated security email or alternative private contact. If neither route exists, ask maintainers through an ordinary public issue to establish a private reporting channel. State only that you need a secure contact; do not reveal vulnerability details. Wait for a verified channel before sending the report.

For a private report, include affected versions or commits, a concise description, prerequisites, reproducible steps using synthetic data, expected versus observed behavior, potential impact, and any proposed mitigation. Include only the minimum sanitized evidence needed. Never send active credentials or unnecessary personal data.

## Coordinated handling

Maintainers should acknowledge receipt, assess impact, agree on a private communication path, develop and verify a fix, and coordinate disclosure with the reporter. Timing depends on severity and available maintainers; no response deadline is promised by this template. Agree on attribution before naming a reporter publicly. Publish a security advisory or release note after a fix or mitigation is ready, without exposing unnecessary exploitation details.

If a secret is exposed, the responsible owner should revoke or rotate it promptly, assess access, and coordinate cleanup. Deleting a file or adding a `.gitignore` rule does not remove a secret from Git history.

## Safe investigation

Investigate only systems and data you are authorized to test. Avoid disrupting services, accessing other people's data, or persisting access. This policy does not grant authorization to test third-party or production systems.

## Maintainer adoption checklist

- [ ] Define supported versions and the security update process.
- [ ] Establish and verify a private reporting route; update this policy.
- [ ] Assign triage, remediation, and disclosure responsibilities.
- [ ] Document dependency review, secret handling, and incident recovery procedures.
- [ ] Review the policy before each release and after reporting-process changes.

This checklist is documentation; it does not enable GitHub features or change organization settings.
