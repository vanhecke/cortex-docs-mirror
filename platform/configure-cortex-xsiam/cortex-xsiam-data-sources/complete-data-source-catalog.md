# What is the data source and connector catalog?
> Learn more about the complete data source and connector catalog available in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: data-ingestion
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/complete-data-source-catalog, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/complete-data-source-catalog, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/complete-data-source-catalog, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/complete-data-source-catalog

[only XSIAM]

The complete data source catalog is a conceptual grouping that is comprised of all configuration points available for data ingestion across Cortex XSIAM. It represents the aggregate of every integration method, from unified vendor connectors and cloud onboarding wizards to generic on-premise collectors and specialized Marketplace integrations.

[/only]

[only XDR]

The complete data source catalog for Cortex XDR is a conceptual grouping that is comprised of all configuration points available for data ingestion across Cortex XDR. It represents the aggregate of every integration method, from vendor-specific connectors and cloud onboarding wizards to generic on-premise collectors and specialized Marketplace integrations.

[/only]

[only CLOUD-PM CLOUD-RT]

The complete data source catalog for Cortex is a conceptual grouping that is comprised of all configuration points available for data ingestion across Cortex. It represents the aggregate of every integration method—from vendor-specific connectors and cloud onboarding wizards to generic on-premise collectors and specialized Marketplace integrations.

[/only]

The catalog is best understood by categorizing ingestion methods into the following core groups. By consulting the specific documentation sections dedicated to each category as detailed below, you gain a complete overview of all available ingestion options that collectively form the data source and connector catalog.

### Vendor-specific data sources and connectors

[only XSIAM XDR]

This section includes integrations for specific third-party security and IT products, such as Okta, Box, and Salesforce. These include:

* **Connectors**: The strategic, unified experience that allows you to manage all of a vendor's capabilities, such as log collection, automation, and posture, through a single configuration wizard.
* **Standard data collectors**: Traditional built-in API and file-based collection functionalities.

Access to specific connectors depends on your license and tenant onboarding date. For more information, see [What are Cortex Data Sources and Connectors?](what-are-cortex-xsiam-data-sources.md). Configured on the **Data Sources & Integrations** page.

[/only]

[only CLOUD-PM CLOUD-RT]

This section includes integrations for specific third-party security and IT products. These include:

* **Connectors**: The strategic, unified experience that allows you to manage security capabilities, such as Identity Posture and Data Security, through a single configuration wizard.
* **Standard data collectors**: Traditional built-in API and file-based collection functionalities.

Access to specific connectors depends on your license and tenant onboarding date. For more information, see [What are Cortex data sources and connectors?](../../cortex-cloud-data-sources-and-connectors/what-are-cortex-cloud-data-sources.md). Configured on the **Data Sources & Integrations** page.

[/only]

### Cloud Service Provider (CSP) onboarding

[only XSIAM XDR CLOUD-RT]

Cortex provides specialized onboarding wizards for integrating major cloud environments, such as AWS, Azure, GCP, and OCI. These wizards enable streamlined setup for asset discovery, cloud posture/runtime security, and log collection across your cloud infrastructure. Configured on the **Data Sources & Integrations** page.

[/only]

[only CLOUD-PM]

Cortex Cloud provides specialized onboarding wizards for integrating major cloud environments, such as AWS, Azure, GCP, and Alibaba Cloud. These wizards enable streamlined setup for asset discovery, cloud posture security, and log collection across your cloud infrastructure. Configured on the **Data Sources & Integrations** page.

[/only]

### Generic on-premise data collectors

Flexible collectors for logs and data from local environments not tied to a specific vendor, including:

[only XSIAM XDR CLOUD-RT]

* **Broker VM applets**, such as Syslog Collector and Database Collector, configured using the **Broker VMs** page.
* **XDR Collectors (XDRC)** for on-host log collection, configured on the **XDR Collectors** page.

[/only]

[only CLOUD-PM]

* **Broker VM applets**, such as DSPM Fileshare, configured using the **Broker VMs** page.

[/only]

### Marketplace content packs (integrations)

Packages that offer rich security content, often including a collection integration for data ingestion alongside automation components.

[only XSIAM XDR]

* **New Tenants**: For tenants onboarded after July 26, 2026, standalone Marketplace integrations managed by Palo Alto Networks that have been consolidated into unified connectors are hidden from the catalog. These integrations are managed as sub-capabilities within the relevant vendor connector on the **Data Sources & Integrations** page. Partner and community-contributed integrations remain visible and available as standalone packs in the [Marketplace](../marketplace.md) catalog.
* **Existing Tenants**: Continue to use Marketplace integrations for services not yet migrated to the connector framework for your account. These are installed from **Settings → Configurations → Marketplace** and configured using the Data Source Onboarder on the **Data Sources & Integrations** page.

[/only]

[only CLOUD-PM CLOUD-RT]

* **New Tenants**: For tenants onboarded after July 26, 2026, standalone Marketplace integrations managed by Palo Alto Networks that have been consolidated into unified connectors are hidden from the catalog. These integrations are managed as sub-capabilities within the relevant vendor connector on the **Data Sources & Integrations** page. Partner and community-contributed integrations remain visible and available as standalone packs in the Marketplace catalog.
* **Existing Tenants**: Continue to use Marketplace integrations for services not yet migrated to the connector framework for your account. These are installed from **Settings → Configurations → Marketplace** and configured using the Data Source Onboarder on the **Data Sources & Integrations** page.

[/only]

### Palo Alto Networks integrations

[only XSIAM CLOUD-RT]

These integrations include both traditional data sources and new unified connectors to ensure deep telemetry ingestion and seamless cross-platform orchestration across the Palo Alto Networks security stack, such as Next-Generation Firewall and Prisma Access, configured on the **Data Sources & Integrations** page.

[/only]

[only XSIAM]

### Cloud Posture and Runtime Security data sources

[/only]

[only CLOUD-PM]

These integrations include new unified connectors to ensure deep telemetry ingestion and seamless cross-platform orchestration across the Palo Alto Networks security stack, configured on the **Data Sources & Integrations** page.

[/only]

[only CLOUD-PM CLOUD-RT]

#### Cloud Posture and Runtime Security

[/only]

[only XSIAM CLOUD-PM CLOUD-RT]

These data sources provide agentless visibility and real-time control over cloud risks by using cloud-native APIs to monitor misconfigurations and secure container environments. These data sources are configured:

[/only]

[only XSIAM CLOUD-RT]

* Using Broker VM applets, such as AppSec Transporter, configured using the **Broker VMs** page.
* On the **Data Sources & Integrations** page.

[/only]

[only XDR]

These integrations include both traditional data sources and new unified connectors to ensure deep telemetry ingestion and seamless cross-platform orchestration across the Palo Alto Networks security stack, such as Next-Generation Firewall, configured on the **Data Sources & Integrations** page.

[/only]

[only CLOUD-PM]

* Using Broker VM applets, such as DSPM Fileshare, configured using the **Broker VMs** page.
* On the **Data Sources & Integrations** page.

[/only]
