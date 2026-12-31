# Cortex CLI API Security command line reference guide
> Reference Cortex CLI commands for API Security scans in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/reference-and-developer-docs/about-cortex-cli/cortex-cli-for-api-security/cortex-cli-api-security-command-line-reference-guide, cortex-cloud-posture-management/cortex-cli/cortex-cli-for-api-security/cortex-cli-api-security-command-line-reference-guide, cortex-cloud-runtime-security/cortex-cli/cortex-cli-for-api-security/cortex-cli-api-security-command-line-reference-guide

[only XSIAM CLOUD-PM]

Use these API Security-specific commands and flags to run scans with the Cortex CLI. Refer to [Cortex CLI common command line reference guide](../cortex-cli-common-command-line-reference-guide.md) for common flags that apply across all supported modules.

[/only]

[only CLOUD-RT]

This reference guide describes the dedicated API Security commands and flags, including the structure of base commands and subcommands. Refer to [Cortex CLI common command line reference guide](../cortex-cli-common-command-line-reference-guide.md) for Cortex CLI commands common to all supported modules.

[/only]

| Value | Description |
|---|---|
| `--scanned-app-url` (string) | Base URL of the app to scan (required) |
| `--api-spec-file` (string) | Path to the API specification file (required) |
| `--api-spec-type` (string) | Type of the API specification ('openapi) (default "openapi") |
| `--auth-file` (string) | Path to the authentication file (optional). For more information on authentication, refer to Cortex CLI for API Security |
| `--concurrency` (int) | Concurrency limit for scan requests (default 5) |
| `--java-location` (string) | Path to the Java (version >= 11) binary file (default: Java) |
| `--no-publish` (boolean) | Avoid publish results to Cortex |
| `--output-file` (string) | Output path for the report file (optional) |
| `--timeout` (int) | Scan timeout in seconds (default 300) |
| `--zap-port` (int) | Listening port to be used by ZAP (default 35391) |
