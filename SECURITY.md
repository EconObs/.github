# Security Policy

EconObs takes the security, integrity, and responsible handling of information seriously.

As an independent research initiative focused on automated observation systems, financial intelligence (FININT), and economic data collection, we recognize that security is an essential part of reliable and reproducible research.

This document establishes the organization-wide security principles and vulnerability disclosure guidelines applicable to EconObs projects.

Individual repositories may define additional security requirements, supported versions, reporting channels, and technical procedures.

**Repository-specific security policies take precedence whenever they provide more detailed instructions.**

---

## 1. Security Scope

This policy covers security concerns related to software, infrastructure, automation, and data collection systems maintained by EconObs.

Examples include:

- Software vulnerabilities and exploitable implementation flaws.
- Authentication and authorization weaknesses.
- Exposure of API keys, credentials, tokens, or other secrets.
- Insecure configurations and deployment practices.
- Dependency vulnerabilities and supply-chain risks.
- Unauthorized access to systems or collected information.
- Data integrity issues resulting from security weaknesses.
- Vulnerabilities in automated collection and processing pipelines.

Security reports concerning third-party services or external data sources should clearly identify whether the issue originates in an EconObs project or in an external system.

---

## 2. Reporting a Security Vulnerability

If you discover a potential security vulnerability in an EconObs project, we appreciate responsible disclosure.

**Please do not report security vulnerabilities through public GitHub issues, discussions, pull requests, or other public channels.**

Instead, follow these procedures:

1. Check the target repository's `SECURITY.md`, if available.
2. If the repository supports GitHub Private Vulnerability Reporting, use its private reporting mechanism.
3. Otherwise, use the private reporting channel explicitly identified by the repository maintainers.
4. If no private reporting channel is documented, contact the maintainers through an appropriate non-sensitive channel to request instructions for private disclosure. Do not include vulnerability details in that initial public contact.

The availability of private vulnerability reporting may differ between repositories and hosting platforms.

Do not assume that this organization-wide document provides a centralized private reporting endpoint.

---

## 3. Information to Include in a Report

To help maintainers investigate a vulnerability, please provide as much relevant information as possible.

A report should ideally include:

- **Affected project:** Repository name and URL.
- **Affected component:** Relevant file, module, endpoint, or service.
- **Affected version:** Release, branch, commit, or deployment context, when known.
- **Vulnerability description:** A concise explanation of the issue.
- **Reproduction steps:** Instructions to reproduce the behavior safely.
- **Potential impact:** Possible consequences and affected components.
- **Evidence:** Relevant logs, screenshots, or proof-of-concept material, when appropriate.

Please avoid including actual credentials, personal information, or unrelated sensitive data in your report.

Never expose real API keys, passwords, tokens, or private datasets as proof of a vulnerability.

---

## 4. Coordinated Vulnerability Disclosure

EconObs encourages coordinated vulnerability disclosure.

The objective is to provide maintainers with a reasonable opportunity to investigate, understand, and address a security issue before technical details become publicly available.

We ask security researchers to:

- Allow maintainers reasonable time to investigate reported vulnerabilities.
- Avoid publicly disclosing exploitable details before coordination.
- Avoid accessing, modifying, or exfiltrating data beyond what is strictly necessary to demonstrate a vulnerability.
- Avoid disrupting services or interfering with third-party systems.
- Respect the confidentiality of information exchanged during the investigation.

Maintainers will make reasonable efforts to:

1. Acknowledge the report.
2. Assess its validity and potential impact.
3. Identify affected projects and versions.
4. Coordinate remediation when necessary.
5. Communicate relevant updates to the reporter.
6. Publish appropriate security information when disclosure is considered safe.

As an independent research initiative, response and remediation times may vary according to project activity, complexity, and maintainer availability.

We aim to acknowledge reports within seven calendar days whenever practical. This is a target, not a guaranteed service-level agreement.

Public disclosure should be coordinated whenever possible, taking into account the severity of the issue, available remediation, and potential impact on users.

---

## 5. Security Expectations Across Projects

EconObs projects should adopt security practices proportional to their scope, complexity, and operational exposure.

We encourage maintainers and contributors to follow these principles.

### 5.1 Secrets and Credentials

- Never commit API keys, passwords, tokens, private certificates, or other credentials.
- Use environment variables or appropriate secret-management mechanisms.
- Keep local configuration and secrets outside version control.
- Provide example configuration files without real credentials.
- Rotate exposed credentials as soon as possible.

If a credential is accidentally committed, removing it from the latest commit is not sufficient. Its exposure must be treated as a potential compromise.

### 5.2 Dependencies and Supply Chain

- Prefer maintained and trustworthy dependencies.
- Review dependency licensing and security implications.
- Avoid unnecessary dependencies.
- Keep critical dependencies reasonably up to date.
- Investigate relevant vulnerability advisories.
- Protect automated build and deployment workflows.

### 5.3 APIs and External Integrations

- Respect authentication requirements and access restrictions.
- Follow documented API usage policies and rate limits.
- Apply appropriate timeouts and error handling.
- Validate external responses before processing them.
- Avoid exposing internal implementation details through public interfaces.
- Protect integration credentials and configuration.

### 5.4 Data Protection and Integrity

- Collect only information necessary for the project's stated objectives.
- Avoid unnecessary storage or exposure of personal information.
- Preserve the distinction between original source data and processed information.
- Document relevant data transformations and integrity checks.
- Respect applicable licensing, privacy, and data-access restrictions.

Data integrity is particularly important for financial intelligence and economic observation systems.

Incorrect, manipulated, incomplete, or improperly attributed information can compromise research conclusions even when no conventional software vulnerability exists.

### 5.5 Automation and Infrastructure

Projects using automated workflows, CI/CD pipelines, scheduled collectors, or deployment infrastructure should consider:

- Least-privilege access.
- Secure handling of workflow secrets.
- Restricted permissions for automation tokens.
- Validation of external inputs.
- Protection of deployment environments.
- Appropriate logging without exposing sensitive information.

The specific implementation is determined by each repository.

---

## 6. External Data Sources and Responsible Research

EconObs interacts with external sources, which may include central banks, treasuries, financial institutions, exchanges, regulatory agencies, and public data providers.

Contributors must respect the security and operational boundaries of these systems.

The following activities are not authorized merely because a source is publicly accessible:

- Circumventing authentication or access controls.
- Exploiting vulnerabilities in third-party infrastructure.
- Bypassing usage restrictions or rate limits.
- Accessing private or restricted information without authorization.
- Disrupting external services through excessive or abusive requests.

Research and automation must remain within applicable legal, technical, and contractual boundaries.

When a security issue is identified in an external data provider, it should be reported through that provider's appropriate disclosure channel.

---

## 7. Supported Versions

EconObs does not establish a universal supported-version policy for all repositories.

Each project is responsible for documenting its own:

- Supported releases.
- Maintenance status.
- Security update expectations.
- End-of-life versions, when applicable.

Experimental, archived, and inactive projects may have limited or no ongoing security maintenance.

Please consult the target repository's documentation for its current status.

---

## 8. Security Advisories and Public Disclosure

When a vulnerability has been investigated and addressed, maintainers may publish a security advisory containing relevant information.

Depending on the circumstances, an advisory may include:

- Affected versions and components.
- Vulnerability classification and severity.
- Potential impact.
- Remediation and upgrade instructions.
- Available workarounds.
- Relevant acknowledgments.

Disclosure should provide enough information to help users understand and mitigate the issue without unnecessarily exposing systems that remain vulnerable.

Security advisories and public announcements should be coordinated with the affected project's maintainers.

---

## 9. Scope and Limitations

This policy describes the security practices and disclosure expectations of the EconObs organization.

It does not constitute a guarantee of uninterrupted maintenance, security updates, incident response availability, or remediation within a specific timeframe.

EconObs is an independent research initiative, and project maintenance capacity may vary.

Individual repositories may establish additional policies based on their technical and operational requirements.

---

## 10. Contact and Additional Resources

For project-specific security instructions, consult the relevant repository's security documentation.

Additional organizational guidelines:

- [EconObs Organization](https://github.com/EconObs)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Community Code of Conduct](CODE_OF_CONDUCT.md)
- [EconObs GitHub Projects](https://github.com/orgs/EconObs/projects)

External security references:

- [GitHub Security Policies](https://docs.github.com/en/code-security)
- [Open Source Security Foundation (OpenSSF)](https://openssf.org/)
- [Open Source Vulnerability Guide](https://oss-vulnerability-guide.openssf.org/)

---

**Security is a shared responsibility. Responsible disclosure, transparent practices, and reproducible investigation help protect both our projects and the broader open-source ecosystem.**
