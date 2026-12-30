# Scan settings

Path: Cortex Cloud Application Security > Settings > Application Security settings > Scan settings
Source: https://cortex-docs.paloaltonetworks.com/application-security/settings/application-security-settings/scan-settings
Products: cortex-cloud, appsec
Summary: Control which scanners run on each repository and how pull request scans behave.
**Scan** configuration decides which scanners run on each repository and how pull request scans behave. Each repository is set to one of two modes:

* **Global**: The repository follows the tenant baseline on Global Scan Configuration. Every change to the baseline reaches it. See global-scan-configurations
* **Custom**: The repository keeps its own settings. Later changes to the baseline do not reach it. See custom-scan-configurations
