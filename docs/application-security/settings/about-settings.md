# About Settings

Path: Cortex Cloud Application Security > Settings > About Settings
Source: https://cortex-docs.paloaltonetworks.com/application-security/settings/about-settings
Products: cortex-cloud, appsec
Summary: Baseline controls for Application Security and Supply Chain Security.
The settings within the Configurations menu provide security administrators with the operational controls to establish baselines for Application Security and Supply Chain Security.

These tenant and repository-level settings define how Cortex Cloud handles security data, allowing you to:

* Establish scanning baselines to determine exactly what gets scanned
* Set remediation SLAs based on vulnerability severity
* Manage findings by configuring retention windows and backlog classifications
* Verify signatures by registering trusted Cosign public keys for build artifact attestation

**Scope**: Configurations determine how findings are reported, classified, and tracked, but they do not run scans or block workflows themselves. Enforcement—such as blocking a pull request or generating an issue—is handled separately by unified-application-security-policies.

### Prerequisites

* A Cortex Cloud base license with the Application Security add-on.
* At least one onboarded version control integration, so that scan configuration has repositories to govern

### Available settings

Navigate to **Settings** > **Configurations**. Settings are organized by context.

#### **Application Security**

Scroll down to **Application Security** to access:

* **Application Configuration**: Set auto-refresh behaviors, issue target SLAs, and approaching SLA thresholds. See [Configure application settings](application-security-settings/application-settings.md).
* **Issues and Finding Configurations**: Manage SBOM finding classification and PR and CI finding retention windows. See [Configure issues and findings settings](application-security-settings/issues-and-findings-settings.md).
* **Global Scan Configuration**: Establish your tenant scan baseline. See [Configure scan settings](application-security-settings/scan-settings/global-scan-configurations.md).

**Note**: Custom scan settings for individual repositories are not in this group. They are set on each repository, from **Data Sources & Integrations**. See [Configure custom repository scan settings](application-security-settings/scan-settings/custom-scan-configurations.md).

#### **Supply Chain Security**

**Attestation**: Register, rotate, and delete trusted Cosign public keys. See [Supply Chain Security settings](supply-chain-security-settings.md).

### Who uses these settings

* AppSec Admin (governance). Decides SLA targets, whether pre-existing dependency vulnerabilities enter as new work, and the tenant scan baseline. Each decision changes what every dashboard and SLA report shows
* DevSecOps engineer (operations). Applies custom scan settings to individual repositories, registers signing keys that pipelines use, and automates key management through the API

### Roles and access

Access to Application Security settings and tasks requires the following specific roles and permissions:

* **Open the Application Security settings group**: Requires an administrator role or the AppSec Admin role
* **View Global Scan Configuration**: Requires the Asset Inventory permission.
* E**dit the tenant scan baseline**: Requires the Application Security Global Scan View/Edit permission; without it, the page is read-only
* **Open and save a repository's Scan Configuration**: Requires the Asset Inventory permission and access to Data Sources (this includes switching the repository between Global and Custom)
* **Attestation**: Register, rotate, and delete attestation public keys - Requires the AppSec Admin role

IMPORTANT: Any user with the Asset Inventory permission can move a repository off the tenant baseline by switching the repository to Custom.

### 
