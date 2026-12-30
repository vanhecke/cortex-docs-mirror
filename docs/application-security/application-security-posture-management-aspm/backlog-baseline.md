# Backlog baseline

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Backlog baseline
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/backlog-baseline
Products: cortex-cloud, appsec
Summary: Backlog represents pre-existing code issues discovered by a scanner's first run or by new rules.
In managing application security, it's crucial to distinguish between backlog issues and new issues. Backlog issues represent the security technical debt- vulnerabilities that existed in a code repository or branch before a security scanner's initial run, or were uncovered by new scanner capabilities or rules. This collection defines a historical **backlog point** for a codebase. New issues are fresh vulnerabilities introduced into the codebase, typically through recent changes such as pull requests. This classification allows you to implement tailored security policies and prioritize remediation efforts more effectively.

For SCA vulnerabilities, the **Treat existing SBOM findings as new** setting decides whether vulnerabilities detected in existing dependencies count as new. The classification is set once, at detection, and changing the setting does not reclassify existing findings. See [#treat-existing-sbom-findings-as-new](../settings/application-security-settings/issues-and-findings-settings.md).
