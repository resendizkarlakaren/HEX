# ❦ HEX — Security Policy

**Version:** 0.1  
**Status:** Proposed policy · open for review  
**Scope:** Public HEX repositories and software maintained under the HEX project

## 1. Purpose and current status

HEX is an evolving research and experimental software environment. Its components may differ in maturity, maintenance status, deployment model, and security guarantees.

This policy describes how to report potential security vulnerabilities and how HEX intends to handle them. It does not imply that every component is production-ready, continuously monitored, or covered by a formal security response team.

**Do not assume that experimental software is suitable for sensitive, safety-critical, or production use without an independent assessment.**

## 2. Supported scope

Please report potential vulnerabilities affecting:

- Source code, scripts, packages, and build or release workflows maintained in HEX repositories.
- Authentication, authorization, access controls, and secrets handling in HEX-maintained services.
- Data exposure, privacy boundaries, and unintended access to restricted information.
- Dependencies or integrations where the issue creates a demonstrable risk to a HEX-maintained component.
- Repository configuration or automation that could compromise project assets, contributors, or users.

For third-party services and dependencies, report the issue to the responsible provider as appropriate. HEX can assess project-specific impact but cannot promise to remediate systems it does not maintain.

## 3. How to report

**Please do not disclose suspected vulnerabilities in public issues, pull requests, discussions, commit messages, or social media before coordinated disclosure.**

Preferred route:

1. Check whether GitHub Private Vulnerability Reporting is enabled for the affected repository. If available, use that private reporting channel.
2. If it is not available, use the maintainer's private contact route listed in the repository profile or request a private security contact without including exploit details in a public message.
3. If neither route is available, do not publish sensitive technical details. Ask for a private reporting channel first.

Do not send passwords, access tokens, private keys, personal data, or unrelated confidential information in a report.

## 4. What to include

A useful report may include:

- A concise description of the suspected vulnerability.
- The affected repository, component, version, branch, or commit, if known.
- Conditions required to reproduce the issue.
- A minimal proof of concept that avoids accessing, modifying, or exposing other people's data.
- Potential impact and realistic attack scenarios.
- Any suggested mitigation, if known.

Please redact secrets, personal information, and data belonging to other people. Do not test against systems or accounts without authorization.

## 5. Researcher expectations and safe testing

Security research must be conducted in good faith and within authorized boundaries.

Do not:

- Access, modify, delete, or exfiltrate data that does not belong to you.
- Disrupt services, degrade availability, or conduct denial-of-service testing.
- Use social engineering, phishing, or physical attacks against contributors or users.
- Persist access, install malware, or pivot to unrelated systems.
- Publish exploit details before giving the maintainer a reasonable opportunity to assess and address the issue.

If you unintentionally encounter personal or confidential information, stop testing, do not copy or disclose it, and report the exposure privately.

HEX will aim to avoid legal escalation against good-faith research that follows this policy, but this statement is not a legal guarantee or a waiver of rights held by third parties.

## 6. Acknowledgement, assessment, and disclosure

The maintainer or a designated security reviewer will assess reports within the available project capacity.

Where practicable, the process will be:

1. Acknowledge receipt.
2. Confirm whether the report is within scope.
3. Assess severity, affected versions, reproducibility, and potential impact.
4. Coordinate a mitigation, fix, or documented decision.
5. Agree on a disclosure approach with the reporter, taking user safety and applicable obligations into account.
6. Publish relevant advisories or release notes when disclosure is appropriate.

HEX does not currently promise a fixed acknowledgement, remediation, or disclosure timeline, nor does it operate a bug bounty unless one is separately announced.

If a report is out of scope, cannot be reproduced, or cannot be addressed, the reporter should be informed where a response channel exists.

## 7. Secrets and incident handling

Never commit credentials, API keys, private keys, tokens, or production secrets to a repository. Use appropriate secret-management facilities and least-privilege access.

If a secret is exposed:

- Revoke or rotate it immediately through the service that issued it.
- Assess what systems and data it could access.
- Remove the secret from active configuration and prevent further exposure.
- Treat repository history, forks, logs, caches, and artifacts as potentially containing copies; deleting the visible file alone may not be sufficient.
- Record the incident and corrective actions without reproducing the secret.

For incidents involving personal data or confidential information, restrict access, preserve necessary evidence safely, and follow applicable legal and contractual obligations.

## 8. Security status and limitations

Unless a repository or release explicitly states otherwise:

- No security support period is guaranteed.
- No service-level agreement or incident response time is implied.
- No formal penetration test or independent security certification is implied.
- Experimental branches and prototypes may contain known limitations.
- Users are responsible for assessing suitability before deployment.

Specific components may publish additional security notes or support commitments.

## 9. Revision and transparency

Security policy changes should be versioned and recorded. Public incident communication should provide useful information without exposing exploit details, personal data, or information that would put users at further risk.

**Guiding principle:** Security is a shared responsibility, but reporting channels, response capacity, and project commitments must be represented honestly.

❦ Private by default for vulnerability reports. Explicit in scope. Auditable in response. Evolvable through review.
