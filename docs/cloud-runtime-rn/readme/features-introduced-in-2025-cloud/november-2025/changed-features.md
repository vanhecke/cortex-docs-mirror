# Changed Features

Path: Cortex Cloud Runtime Security Release Information > Features introduced in 2025 > November 2025 > Changed Features
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security-rn/readme/features-introduced-in-2025-cloud/november-2025/changed-features
Products: cortex-cloud, cortex-cloud-runtime
- Threat Intelligence: Due to the deprecation of AutoFocus, the AutoFocus integration option has been removed from the Threat Intelligence screen under Settings.
- Threat Intelligence: Due to the deprecation of Autofocus, AutoFocus data will no longer appear in cases or issues.
- Support for new Azure DevOps authorization methods: Following Azure's deprecation of existing authorization methods, you must now re-authorize Cortex Cloud applications – or onboard new ones – using Microsoft’s newly supported methods: **Microsoft Entra ID** or a **personal access token (PAT)**. Applications that are not re-authorized will no longer function
- Cortex CLI: **Global Flag and Environment Variable**: You can now define the CA path using the global --ca-cert flag or the `CORTEX_CA_CERTIFICATE` environment variable. As this is a global setting, it must appear before the scan command in the CLI invocation. For example, `cortexcli --ca-cert $CORTEX_CA_CERTIFICATE code scan [flags]`
- Cortex CLI: **Skip certificate verification**: You can now skip SSL certificate validation using the `--no-cert-verify` flag or the `$CORTEX_NO_CERT_VERIFY` environment variable. **Warning**: This configuration is insecure and should only be used in development or testing environments where a valid CA certificate is unavailable
- Cortex CLI: **Current limitation**: Although configured globally, this CA setting is currently applied only to Cortex Cloud Application Security commands. Other modules will adopt this global setting in future updates
- Cortex CLI: **Breaking change - Path removal**: The previous configuration path has been removed. CA definitions must now be placed at the `root` level of your configuration. This new path is required:
- Old (deprecated): `code.ca-cert`
- New: `ca-cert`
- Cortex CLI: Old (deprecated): `code.ca-cert`
- Cortex CLI: New: `ca-cert`
- Cortex CLI: **Action required**: Update your commands and any variables used in CI/CD pipeline variables to use the new path. Failure to do so will cause Application Security scans to fail
