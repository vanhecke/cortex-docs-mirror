# Issue/Finding classification by scanner

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Backlog baseline > Issue/Finding classification by scanner
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/backlog-baseline/issuefinding-classification-by-scanner
Products: cortex-cloud, appsec
Summary: How each scanner classifies issues and findings as Backlog or New.
This table details how security issues and findings are classified as either **Backlog** or **New** based on their originating scanner and specific detection scenarios

- IaC: The first time an IaC detection rule ran against the code repository — Issues added through pull requests that are created by a detection rule which previously ran against this repository — If a new AppSec rule runs against the code repository, the detected issue is considered a **Backlog** issue
- Secrets: The first time a secret was detected on the code repository with a specific signature (out-of-the-box or customer-created) — A secret that was added in a pull request — If a new signature is added/changed in the secret signature engine (by the vendor or by the user), its first run will be considered a **Backlog** issue
- SCA Vulnerabilities: By default, **Treat existing SBOM findings as new** is on, and a new vulnerability on an existing package version is considered a new issue
- SCA Vulnerabilities: If the setting is off, it is considered a **Backlog** issue. See Treat existing SBOM findings as new
- SAST: The first time the SAST scanner sends results on this code repository and file — A SAST finding that was found on a pull request — This classification also applies if you import a SARIF file for a repository.
> **Note:**
> - In some cases/vendors, this is not accurate as findings are deleted every time new findings are uploaded. In such cases, the feature may not be accurate or supported
> - For SAST, the vendor does not support policy in pull requests
 |

> **Note:** ### Note
>
> **Note:** **Scanner updates and new detections**: When a security scanner is updated to support new languages, detection rules, or capabilities, any issues discovered by these new features for existing code are classified as part of the backlog.
