# About Cortex CLI
> Use Cortex CLI to run Code, API, and Cloud Workload Protection scans in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/reference-and-developer-docs/about-cortex-cli, cortex-cloud-posture-management/cortex-cli/cortex-cli, cortex-cloud-runtime-security/cortex-cli/cortex-cli

The Cortex CLI is a unified command-line tool that integrates scanning for [Cloud Workload Protection](about-cortex-cli/cortex-cli-for-cloud-workload-protection.md) (CWP), [API Security](about-cortex-cli/cortex-cli-for-api-security.md) (WAAS), and [Code Security (AppSec)](about-cortex-cli/cortex-cli-for-code-security.md). From a single binary, security teams can enforce organizational policies and proactively detect vulnerabilities, misconfigurations, and exposed secrets across source code, container images, and API specifications.

[only XSIAM]

**Scope**: The Cortex CLI evaluates findings against Unified Application Security Policies and returns structured results with policy correlation, severity breakdowns, and remediation guidance. The Cortex CLI does not create, edit, or delete policies; all policy management operations are performed through Cortex XSIAM or the public API.

[/only]

[only CLOUD-PM CLOUD-RT]

**Scope**: The Cortex CLI evaluates findings against Unified Application Security Policies and returns structured results with policy correlation, severity breakdowns, and remediation guidance. The Cortex CLI does not create, edit, or delete policies; all policy management operations are performed through the Cortex tenant or the public API.

[/only]

## Prerequisites

Before installing and running the Cortex CLI, verify that your environment and account meet the following system and access requirements:

[only XSIAM]

| Prerequisite | Description |
|---|---|
| License | A Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license with the Application Security add-on for Code Security if required. |
| Permissions | The API key must be associated with a user or role that has **CLI Tools** permissions:

[/only]

[only CLOUD-PM CLOUD-RT]

| Prerequisite | Description |
|---|---|
| License | An active Cortex license with the Application Security add-on for Code Security if required |
| Permissions | The API key must be associated with a user or role that has **CLI Tools** permissions:

[/only]

- **View**: grants read-only access (sufficient for `--upload-mode no-upload`).
This role is not supported for CWP, as the CWP system does not support offline mode.

- **View/Edit**: grants full access including scan result upload (required for `--upload-mode upload` and `--upload-mode no-code`)

There are no preconfigured CLI-specific roles. Add the CLI Tools permission to an existing role or create a dedicated custom role.
|

## Capabilities and use cases

The Cortex CLI runs Code Security, Cloud Workload Protection, and API Security scans from one executable. A single set of global flags controls authentication, output format, upload behavior, and error handling across all scan types.

| Scan module | What the scan detects | Use when |
|---|---|---|
| Code Security (AppSec) | Hardcoded secrets, Infrastructure-as-Code (IaC) misconfigurations, and open-source dependency vulnerabilities (SCA). The SCA scanner generates Software Bills of Materials (SBOMs) for supply chain compliance | Developers scan from their terminal before committing code, or a CI/CD pipeline scans the repository during the build |
| Cloud Workload Protection (CWP) | Vulnerabilities and malware in container images. The scan generates SBOMs for the scanned image | A CI build produces a container image that must be scanned before the image is pushed to a production registry |
| API Security | Vulnerabilities, sensitive data leaks, and configuration errors in OpenAPI and Swagger specifications | Application endpoints must be validated for high-risk vulnerabilities and specification leaks as a standard step before deployment |

To enforce security gates in CI/CD, embed the Cortex CLI in build scripts (such as Jenkins or GitHub Actions). The Cortex CLI blocks deployments that violate organizational security policies.

## Next steps

1. [Connect Cortex CLI](about-cortex-cli/connect-cortex-cli.md): Install the Cortex CLI and authenticate it to your tenant.
2. [Cortex CLI usage](about-cortex-cli/cortex-cli-usage.md): Learn the command structure and run your first scan.
3. Configure scans for each module:
   * [Cortex CLI for Code Security](about-cortex-cli/cortex-cli-for-code-security.md)
   * [Cortex CLI for Cloud Workload Protection](about-cortex-cli/cortex-cli-for-cloud-workload-protection.md)
   * [Cortex CLI for API Security](about-cortex-cli/cortex-cli-for-api-security.md)
4. Look up flags and pipeline behavior:
   * [Cortex CLI common command line reference guide](about-cortex-cli/cortex-cli-common-command-line-reference-guide.md)
   * [Exit codes and error handling](about-cortex-cli/exit-codes-and-error-handling.md)
