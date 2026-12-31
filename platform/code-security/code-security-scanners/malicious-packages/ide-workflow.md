# IDE workflow
> Catch malicious packages in the IDE before they are committed.
Applies to: APPSEC
Other versions: APPSEC `../../../application-security-posture-management-aspm/unified-application-security-policies/ide-workflow.md`; APPSEC `../../../software-supply-chain-security/risk-and-remediation/malicious-packages/ide-workflow.md`
src: application-security/code-security/code-security-scanners/malicious-packages/ide-workflow

#### Shift-left context

The IDE is the earliest enforcement point. Surfacing a malicious package in the IDE lets a developer avoid committing an unsafe dependency in the first place.

#### View malicious package warnings in the IDE

The Cortex Cloud IDE extension flags malicious packages in real time, in a dedicated **Malicious Packages** section. The finding sidecar includes the package name, package version, severity, Malicious ID (for example, `MAL-2025-599`), advisory link (for example, `https://osv.dev/vulnerability/MAL-2025-160599`), and the fixed version, if applicable.
