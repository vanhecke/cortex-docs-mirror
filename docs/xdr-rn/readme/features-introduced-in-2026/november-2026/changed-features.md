# Changed Features

Path: Cortex XDR 6.x Release Information > Release Information > Features introduced in 2026 > November 2026 > Changed Features
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-6.x-rn/readme/features-introduced-in-2026/november-2026/changed-features
Products: cortex-xdr
These features have been modified or removed in this release.

**API keys**
- DESCRIPTION: Previously, all users with Public API permissions could see and delete any custom API key in the tenant. Now, non-administrator users can only view and manage the keys they created, and these keys inherit the last editor's access permissions and scope.

**API key audit logging**
- DESCRIPTION: Identify exactly which API key performed a logged action. Audit logs now list the API key itself, instead of showing "N/A" or the name of the user who created the key.

**Object access defaults**
- DESCRIPTION: Cortex XDR now enables all granular access settings for objects by default for new tenants (located under **Settings** > **Configurations** > **Access Management**). Existing tenants remain unchanged.

**Datasets**
- DESCRIPTION: Previously, any user capable of running XQL queries could create or append data to any existing user managed dataset (User, Lookup, Dataset Views, and Correlation datasets) dataset. To prevent unauthorized modifications, user managed datasets now support granular, dataset-level permissions (Create, Viewer, and Editor).

**Identity association with Security cases and issues**
- DESCRIPTION: Identity assets (UAI) are now associated with cases and issues in the Security Domain whenever possible to enhance investigation visibility. This update affects Scope-Based Access Control (SBAC), as viewing these items now requires access to the corresponding Identity assets.

**Scoped access to cases and issues**
- DESCRIPTION: Access now requires either the asset or the endpoint agent in your inventory rather than both, giving teams unified visibility. Existing cases and issues keep their current visibility, except by potentially granting access to certain existing cases that contain manually merged issues with a mix of assets and endpoints.

**Unified connector sub-capabilities**
- DESCRIPTION: The workflow for duplicating custom integration content has changed for tenants onboarded after July 26, 2026, and for specific vendors transitioned to the unified connector experience. For sub-capabilities (integrations) within a unified connector, the **Data Sources & Integrations** page no longer offers duplication or source-code viewing - view the source code in GitHub and use the `demisto-sdk` instead. Integrations not yet transitioned keep the **Duplicate** and **View Source** options.

**Unified Okta connector**
- DESCRIPTION: Control exactly which Okta identity data you collect. A single Okta connector now covers log collection, asset configuration, security posture, and identity prevention.

**Streamlined events list on Android**
- DESCRIPTION: Keep the security events list on your Android device responsive as your event history grows. The mobile agent now stores only recent events, following a retention policy it receives from the server, and loads the list in pages.

**Vulnerability feed update**
- DESCRIPTION: We are deploying significant backend enhancements to our vulnerability feed to deliver higher detection accuracy, reduced false positives, and richer metadata.
**Updates:****• Expanded Coverage (Counts May Increase)**: Expanded and improved vulnerability coverage across Windows, RHEL, Amazon Linux, Rocky Linux, Debian, Oracle Linux, AlmaLinux, Alpine Linux, OpenShift, non-RPM packages, and third-party applications.
**• Package Deduplication (Counts May Decrease)**: Improved deduplication logic for language-specific packages (e.g., Python, Amazon Linux, RHEL) managed by the OS package manager against the underlying OS advisory to eliminate redundant alerts.
**• Severity Scoring & Metadata (Severities May Shift)**: Enriched our vulnerability metadata with merged data from National Vulnerability Database (NVD) and GitHub Advisory Database (GHSA):• Previously unscored vulnerabilities now have assigned scores.• Standardized legacy labels (e.g., unimportant changes to info).• Corrected vendor severity ratings for Oracle, Debian, Ubuntu, RHEL, AlmaLinux, SUSE, and Windows (some severity ratings will rightfully shift).• Added contextual metadata for Go, RedHat, and Busybox advisories.
**Impact**: Changes in vulnerability counts and severity distributions, which may in turn impact SLA’s, alerting and ticketing, dashboards or CI/CD quality gates which rely on vulnerability counts or severity thresholds.
 |
