# Scan settings
> Control which scanners run on each repository and how pull request scans behave.
Applies to: APPSEC
src: application-security/settings/application-security-settings/scan-settings

**Scan** configuration decides which scanners run on each repository and how pull request scans behave. Each repository is set to one of two modes:

* **Global**: The repository follows the tenant baseline on Global Scan Configuration. Every change to the baseline reaches it. See [global-scan-configurations](scan-settings/global-scan-configurations.md)
* **Custom**: The repository keeps its own settings. Later changes to the baseline do not reach it. See [custom-scan-configurations](scan-settings/custom-scan-configurations.md)
