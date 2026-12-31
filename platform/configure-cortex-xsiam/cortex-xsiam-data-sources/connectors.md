# Connectors
> Configure connectors that collect and enrich data in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
Topics: data-ingestion
Other versions: DSPM `../../cortex-data-security-data-sources-and-connectors/connectors.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/connectors, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/connectors, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/connectors, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/connectors, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/connectors

[only XSIAM CLOUD-PM CLOUD-RT]

Connectors represent the new, strategic approach for integrating third-party services and data sources into Cortex. A connector consolidates all of a vendor's security capabilities, such as log collection, automation and remediation, and posture management, into a single, uniquely named entry with a guided configuration wizard.

[/only]

[only XDR]

Connectors represent the new, strategic approach for integrating third-party services and data sources into Cortex XDR. A connector consolidates all of a vendor's security capabilities, such as log collection and automation and remediation, into a single, uniquely named entry with a guided configuration wizard.

[/only]

[only AGENTIX]

Connectors represent the new, strategic approach for integrating third-party services and data sources into Cortex AgentiX. A connector consolidates all of a vendor's security capabilities, such as automation and remediation, into a single, uniquely named entry with a guided configuration wizard.

[/only]

### Benefits of the unified connector experience

This unified approach provides several key benefits:

[only XSIAM XDR]

* **Security-capability-driven setup**: If a connector wizard is available for your tenant, you can disregard the manual configuration steps on the [Cortex Developer Docs for Marketplace (PAN DEV)](https://cortex.marketplace.pan.dev/marketplace/) site. Yet, you should still refer to [PAN DEV](https://cortex.marketplace.pan.dev/marketplace/) for specific information related to the integration (now referred to as a **sub-capability** in the new connector world), such as:
  * Fetched incidents data
  * Commands
  * Other specific technical details related to the integration
* **Selective capability onboarding**: For vendors with multiple services (such as Microsoft 365 or Google Workspace), you can choose to enable the full suite at once or select individual **sub-capabilities** (integrations) as needed. Additional capabilities can be enabled later without disrupting your existing configuration.
* **Wizard-driven setup**: The configuration wizard dynamically adjusts its steps based on the specific capabilities you choose to enable for that vendor.
* **Centralized vault credentials**: Authenticate your connectors directly with stored vault credentials instead of manually entering credentials, extending standard platform security across all capabilities.\
  You can configure and save vault credentials under **Settings** → **Configurations** → **Integrations** → **Credentials**.

[/only]

[only CLOUD-PM CLOUD-RT]

* **Security-capability-driven setup**: If a connector wizard is available for your tenant, you can disregard the manual configuration steps on the [Cortex Developer Docs for Marketplace (PAN DEV)](https://cortex.marketplace.pan.dev/marketplace/) site. Yet, you should still refer to [PAN DEV](https://cortex.marketplace.pan.dev/marketplace/) for specific information related to the integration (now referred to as a **sub-capability** in the new connector world), such as:
  * Fetched incidents data
  * Commands
  * Other specific technical details related to the integration
* **Selective capability onboarding**: For vendors with multiple services (such as Microsoft 365 or Google Workspace), you can choose to enable the full suite at once or select individual **sub-capabilities** (integrations) as needed. Additional capabilities can be enabled later without disrupting your existing configuration.
* **Wizard-driven setup**: The configuration wizard dynamically adjusts its steps based on the specific capabilities you choose to enable for that vendor.
* **Centralized vault credentials**: Authenticate your connectors directly with stored vault credentials instead of manually entering credentials, extending standard platform security across all capabilities.\
  You can configure vault credentials under **Settings** → **Configurations** → **Integrations** → **Credentials**.

[/only]

[only AGENTIX]

* **Security-capability-driven setup**: If a connector wizard is available for your tenant, you can disregard the manual configuration steps on the [Cortex Developer Docs for Marketplace (PAN DEV)](https://cortex.marketplace.pan.dev/marketplace/) site. Yet, you should still refer to [PAN DEV](https://cortex.marketplace.pan.dev/marketplace/) for specific information related to the integration (now referred to as a **sub-capability** in the new connector world), such as:
  * Fetched incidents data
  * Commands
  * Other specific technical details related to the integration
* **Selective capability onboarding**: For vendors with multiple services, you can choose to enable the full suite at once or select individual **sub-capabilities** (integrations) as needed. Additional capabilities can be enabled later without disrupting your existing configuration.
* **Wizard-driven setup**: The configuration wizard dynamically adjusts its steps based on the specific capabilities you choose to enable for that vendor.
* **Centralized vault credentials**: Authenticate your connectors directly with stored vault credentials instead of manually entering credentials, extending standard platform security across all capabilities.\
  You can configure and save vault credentials under **Settings** → **Configurations** → **Integrations** → **Credentials**.

[/only]

### Manage connectors and instances

Cortex provides a unified table to view and manage all your connectors, data sources, and integration instances. To manage your configurations, navigate to **Settings** → **Data Sources & Integrations**.

* **Connector-based structure**: The main table follows a connector-based structure, allowing you to manage complex entities that run multiple use cases in parallel. For each connector, you can see the associated instances below it in an inner table.
* **Accessing instances**: You can access instance details in two ways: using the side panel, or by clicking a connector to open its inner table. Note that for certain connectors, an inner table is not available, and you must use the side panel.
* **Search capabilities**: You can search for specific instances by name across the entire catalog. Use the free search on the main table to find connectors, or search specifically for an instance name within an open inner table.
* **Status monitoring**: To help you identify issues quickly, the instances table is sorted by default based on status severity:\
  1\. **Error** (most critical)\
  2\. **Authorization Failure**\
  3\. **Warning**\
  4\. **Connected** (healthy)
* **Instance actions**: Perform actions directly from the table row, such as viewing **Fetch History**, showing **Classifiers**, or editing the configuration. You can also open the **Instances side panel** for a focused view of instances belonging to a specific connector.

### The connector configuration experience

The configuration workflow depends on your onboarding date and the specific connector you are enabling. The transition to the unified experience is designed to support both existing and new customers within a single guide. Each connector topic specifies the license supported and whether it is available to all customers or only to those who received Cortex starting July 26, 2026.

* **New customers** (onboarded after July 26, 2026): You will see the updated connector experience across the entire catalog.
* **Existing customers** (onboarded before July 26, 2026): You have immediate access to a subset of the unified catalog. For other Marketplace integrations, you will continue to use the legacy implementation until those specific connectors are enabled for your tenant.

#### Connector wizard

When using a unified connector, you follow a guided wizard within Cortex.

* **Security-capability-driven setup**: If a connector wizard is available for your tenant, you can disregard the manual configuration steps on the Palo Alto Networks Developer (PAN DEV) site.
* **PAN DEV technical reference**: While the wizard handles the setup process, you should still refer to the [Cortex Developer Docs for Marketplace (PAN DEV)](https://cortex.marketplace.pan.dev/marketplace/) for specific technical information related to the service (sub-capability), such as:
  * Fetched Incidents Data
  * Available Commands
  * Other integration-specific data schemas and required fields not provided in the wizard.

#### Legacy Marketplace implementation

[only XSIAM]

For integrations that are not yet available as a unified connector for your tenant, you will continue to use the legacy implementation. Additionally, partner-managed and community-contributed integrations remain outside the unified connector framework and must be managed as standalone integrations via Marketplace. These do not feature a configuration wizard and require following the setup instructions on the [Cortex Developer Docs for Marketplace (PAN DEV)](https://cortex.marketplace.pan.dev/marketplace/) site for all configuration steps. For more information, see [Marketplace](../marketplace.md).

[/only]

[only XDR AGENTIX]

For integrations not yet available as a unified connector for your tenant, you will continue to use the legacy implementation. These do not feature a configuration wizard and require following the setup instructions on the [Cortex Developer Docs for Marketplace (PAN DEV)](https://cortex.marketplace.pan.dev/marketplace/) site for all configuration steps. For more information, see [Marketplace](../marketplace.md).

[/only]

[only CLOUD-PM CLOUD-RT]

For integrations not yet available as a unified connector for your tenant, you will continue to use the legacy implementation. These do not feature a configuration wizard and require following the setup instructions on the [Cortex Developer Docs for Marketplace (PAN DEV)](https://cortex.marketplace.pan.dev/marketplace/) site for all configuration steps. For more information, see Marketplace.

[/only]

### Connectivity and capabilities

Unified connectors group vendor functionality into specific security capabilities. Depending on the connector selected, the wizard will present options based on the following possible capabilities:

* **Automation and Remediation**: Run automated actions and remediation commands against the connected service.
* **Fetch Issues**: Fetch issues and incidents from the connected service for investigation and response.
* **Log Collection**: Collect and ingest logs and events from the connected service.
* **Threat Intelligence and Enrichment**: Ingest threat intelligence and enrich indicators using data from the connected service.
* **Fetch Assets and Vulnerabilities**: Fetch assets and vulnerabilities from the connected service into the Unified Asset Inventory.
* **Fetch Secrets**: Retrieve secrets and credentials from the connected service.
* **Security Posture**: Detect, monitor, and alert on the security settings and configurations of your SaaS applications.
* **Data Security**: Scan and protect sensitive data, including files, attachments, and records within the service.
* **Identity Posture**: Maintain visibility and control over SaaS-based identities, including users, groups, roles, and granular permissions.
* **Agent Security Scanning**: Monitor and assess the security posture and activity of agents within the service environment.

For connectors that support multiple services or complex configurations, these capabilities may be further divided into **sub-capabilities**. For example, a single connector might allow you to independently enable "Users" and "Groups" under the Identity Posture capability.

Access to specific connectors and their individual sub-capabilities is determined by your tenant license and onboarding date.

Connectors are configured by navigating to **Settings → Data Sources & Integrations → + Add New**.

### Marketplace integrations not supported via connectors

The following Marketplace integrations remain outside the unified connector framework and must be managed as standalone integrations via the Marketplace. For these integrations, use the existing Marketplace configuration and documentation:

[only XSIAM XDR CLOUD-RT AGENTIX]

| Integration Name | Category |
|---|---|
| [AWS-SNS-Listener](https://xsoar.pan.dev/docs/reference/integrations/aws-sns-listener) | Infrastructure |
| [Core REST API](https://xsoar.pan.dev/docs/reference/integrations/core-rest-api) | System / API |
| [Cortex Core - IOC](https://xsoar.pan.dev/docs/reference/integrations/cortex-core---ioc) | System |
| [Cortex Core - IR](https://xsoar.pan.dev/docs/reference/integrations/cortex-core---ir) | System |
| [Generic Export Indicators Service](https://xsoar.pan.dev/docs/reference/integrations/edl) | Networking |
| [Generic Webhook](https://xsoar.pan.dev/docs/reference/integrations/generic-webhook) | Utility |
| [Image OCR](https://xsoar.pan.dev/docs/reference/integrations/image-ocr) | Utility |
| [Microsoft Teams](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams) | Collaboration |
| [Palo Alto Networks WildFire Reports](https://xsoar.pan.dev/docs/reference/integrations/wild-fire-reports) | Security |
| [Rasterize](https://xsoar.pan.dev/docs/reference/integrations/rasterize) | Utility |
| [TAXII Feed](https://xsoar.pan.dev/docs/reference/integrations/taxii-feed) | Threat Intel |
| [TAXII2 Server](https://xsoar.pan.dev/docs/reference/integrations/taxii2-server) | Threat Intel |
| [XQL Query Engine](https://xsoar.pan.dev/docs/reference/integrations/xql-query-engine) | Analytics |
| [Zoom](https://xsoar.pan.dev/docs/reference/integrations/zoom) | Collaboration |

[/only]

[only CLOUD-PM]

| Integration Name | Category |
|---|---|
| [AWS-SNS-Listener](https://xsoar.pan.dev/docs/reference/integrations/aws-sns-listener) | Infrastructure |
| [Core REST API](https://xsoar.pan.dev/docs/reference/integrations/core-rest-api) | System / API |
| [Cortex Core - IOC](https://xsoar.pan.dev/docs/reference/integrations/cortex-core---ioc) | System |
| [Cortex Core - IR](https://xsoar.pan.dev/docs/reference/integrations/cortex-core---ir) | System |
| [Generic Export Indicators Service](https://xsoar.pan.dev/docs/reference/integrations/edl) | Networking |
| [Generic Webhook](https://xsoar.pan.dev/docs/reference/integrations/generic-webhook) | Utility |
| [Image OCR](https://xsoar.pan.dev/docs/reference/integrations/image-ocr) | Utility |
| [Microsoft Teams](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams) | Collaboration |
| [Rasterize](https://xsoar.pan.dev/docs/reference/integrations/rasterize) | Utility |
| [TAXII Feed](https://xsoar.pan.dev/docs/reference/integrations/taxii-feed) | Threat Intel |
| [TAXII2 Server](https://xsoar.pan.dev/docs/reference/integrations/taxii2-server) | Threat Intel |
| [Palo Alto Networks WildFire Reports](https://xsoar.pan.dev/docs/reference/integrations/wild-fire-reports) | Security |
| [XQL Query Engine](https://xsoar.pan.dev/docs/reference/integrations/xql-query-engine) | Analytics |
| [Zoom](https://xsoar.pan.dev/docs/reference/integrations/zoom) | Collaboration |

[/only]
