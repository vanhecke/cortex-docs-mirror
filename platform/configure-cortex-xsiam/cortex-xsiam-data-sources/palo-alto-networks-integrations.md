# Palo Alto Networks integrations
> Configure Palo Alto Networks integrations for Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
Topics: data-ingestion
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/palo-alto-networks-integrations, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/palo-alto-networks-integrations, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/palo-alto-networks-integrations, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/palo-alto-networks-integrations

[only XSIAM XDR CLOUD-RT AGENTIX]

Cortex supports data ingestion and orchestration from other Palo Alto Networks products. These integrations are provided through a combination of traditional data sources and unified connectors, ensuring comprehensive visibility and seamless cross-platform security operations.

[/only]

[only CLOUD-PM]

Cortex Cloud supports data ingestion and orchestration from other Palo Alto Networks products. These integrations are provided through unified Connectors, ensuring comprehensive visibility and seamless cross-platform security operations.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

**Note:**
### Notice

Data collection may require an add-on.

[/only]

### Ingestion methods

[only XSIAM XDR CLOUD-RT AGENTIX]

Depending on the specific product and your tenant onboarding date, integrations are handled via the following methods:

[/only]

[only XSIAM]

* **Connectors**: The strategic, unified approach for integrating Palo Alto Networks services. A connector consolidates multiple security capabilities, such as Automation, Data Security, and Identity Posture, into a single, guided configuration flow.
  * **Availability**: These connectors are available for tenants onboarded after July 26, 2026.
  * **Legacy support**: Existing tenants (onboarded before July 26, 2026) can achieve similar functionality by using the standalone Marketplace integrations linked within each product topic. For more information, see [Marketplace](../marketplace.md).
* **Traditional data sources**: Cortex XSIAM supports streaming data directly from Prisma Access accounts, Prisma Access Browser, Cloud Next-Generation Firewalls (CNGFW), and Next-Generation Firewalls (NGFW), including Panorama devices, to your Cortex XSIAM tenants using the Strata Logging Service.
  * **Direct integration**: New tenants (and tenants upgraded from Cortex XDR to XSIAM) utilize the direct integration of Next-Generation Firewall, including Panorama devices, into Cortex XSIAM. For these tenants, the option to use the Strata Logging Service integration is not available.
  *   **Migration from Strata Logging Service**: For tenants with existing direct integrations to the Strata Logging Service, you can migrate your configurations, such as NGFW and Prisma Access, to Cortex XSIAM before your license expires. This can be done manually via the **Migrate Devices** buttons on the **Data Sources & Integrations** page (recommended more than two weeks before license expiration) or via automatic migration initiated by Cortex XSIAM two weeks prior to expiration.

[/only]

[only XDR]

* **Connectors**: The strategic, unified approach for integrating Palo Alto Networks services. A connector consolidates multiple security capabilities, such as Automation, Data Security, and Identity Posture, into a single, guided configuration flow.
  * **Availability**: These connectors are available for tenants onboarded after July 26, 2026.
  * **Legacy support**: Existing tenants (onboarded prior to July 26, 2026) can achieve similar functionality by using the standalone Marketplace integrations linked within each product topic. For more information, see [Marketplace](../marketplace.md).
* **Traditional data sources**: Cortex XDR supports streaming data directly from Prisma Access accounts, Prisma Access Browser, Cloud Next-Generation Firewalls (CNGFW), and Next-Generation Firewalls (NGFW), including Panorama devices, to your Cortex XDR tenants using the Strata Logging Service.
  * **Direct integration**: New tenants utilize the direct integration of Next-Generation Firewall, including Panorama devices, into Cortex XDR. For these tenants, the option to use the Strata Logging Service integration is not available.
  *   **Migration from Strata Logging Service**: For tenants with existing direct integrations to the Strata Logging Service, you can migrate your configurations, such as NGFW and Prisma Access, to Cortex XDR before your license expires. This can be done manually via the **Migrate Devices** buttons on the **Data Sources & Integrations** page (recommended more than two weeks before license expiration) or via automatic migration initiated by Cortex XDR two weeks prior to expiration.

[/only]

[only CLOUD-RT]

* **Connectors**: The strategic, unified approach for integrating Palo Alto Networks services. A connector consolidates multiple security capabilities, such as Data Security, Identity Posture, and Automation, into a single, guided configuration flow.
  * **Availability**: These connectors are available for tenants onboarded after **July 26, 2026**.
  * **Legacy support**: Existing tenants (onboarded prior to July 26, 2026) can achieve similar functionality by using the standalone Marketplace integrations linked within each product topic. For more information, see Marketplace.
* **Traditional data sources**: Cortex Cloud supports streaming data directly from Prisma Access accounts, Prisma Access Browser, Cloud Next-Generation Firewalls (CNGFW), and Next-Generation Firewalls (NGFW), including Panorama devices, to your Cortex Cloud tenants using the Strata Logging Service.
  * **Direct integration for new tenants**: New tenants (and tenants upgraded from Cortex XDR to Cortex Cloud) utilize the direct integration of Next-Generation Firewall, including Panorama devices, into Cortex Cloud. For these tenants, there’s no option to use the Strata Logging Service integration.
  *   **Migration from Strata Logging Service**: For tenants with existing direct integrations to the Strata Logging Service, you can migrate your configurations, such as NGFW and Prisma Access, to Cortex Cloud before your license expires. This can be done manually via the **Migrate Devices** buttons on the **Data Sources & Integrations** page (recommended more than two weeks before license expiration) or via automatic migration initiated by Cortex Cloud two weeks prior to expiration.

[/only]

[only XSIAM XDR CLOUD-RT]

      **Note**
Roll-back of Strata Logging Service integration migration is not supported.

[/only]

[only CLOUD-PM]

Integrations are handled via the following method:

* **Connectors**: The strategic, unified approach for integrating Palo Alto Networks services. A connector consolidates multiple security capabilities, such as Data Security, Identity Posture, and Automation, into a single, guided configuration flow.
  * **Availability**: These connectors are available for tenants onboarded after **July 26, 2026**.
  * **Legacy support**: Existing tenants (onboarded prior to July 26, 2026) can achieve similar functionality by using the standalone Marketplace integrations linked within each product topic. For more information, see Marketplace.

[/only]

[only AGENTIX]

* **Connectors**: The strategic, unified approach for integrating Palo Alto Networks services. A connector consolidates multiple security capabilities, such as Automation, Data Security, and Identity Posture, into a single, guided configuration flow.
  * **Availability**: These connectors are available for tenants onboarded after July 26, 2026.
  * **Legacy support**: Existing tenants (onboarded prior to July 26, 2026) can achieve similar functionality by using the standalone Marketplace integrations linked within each product topic. For more information, see [Marketplace](../marketplace.md).
* **Standard data sources**: Cortex AgentiX supports streaming data directly from different Palo Alto Networks products.

[/only]

#### Technical reference requirements for connectors

[only XSIAM XDR AGENTIX]

While the unified wizard handles the configuration for new connectors, you should refer to the [Cortex Developer Docs for Marketplace (PAN DEV)](https://cortex.marketplace.pan.dev/marketplace/) site for specific technical information related to the integration (now referred to as a **sub-capability** in the new connector world), such as:

* Fetched Incidents Data
* Available Commands
* Required incident fields and data schemas not provided in the wizard.

**Note:**
**Note**

For many popular vendors, you can choose between distinct types of data sources to fit your needs. Check the available descriptions for each entry in the user interface and documentation to decide which option is most suitable.

[/only]

[only CLOUD-PM CLOUD-RT]

While the unified wizard handles the configuration for new connectors, you should refer to the [Cortex Developer Docs for Marketplace (PAN DEV)](https://cortex.marketplace.pan.dev/marketplace/) for specific technical information related to the integration (now referred to as a sub-capability in the new connector world), such as:

* Fetched incidents data
* Available commands
* Required incident fields and data schemas not provided in the wizard.

[/only]

### General requirements

Ensure you meet the following requirements before configuring your integrations:

[only XSIAM XDR CLOUD-RT]

* Deploy the relevant Palo Alto Networks products, such as NGFW or CNGFW.
* Hold Super User permissions for your Customer Support Portal (CSP) account.
* After your tenant has been activated, navigate to the **Data Sources & Integrations** page in Cortex to configure your integrations.
* All devices and accounts allocated to your CSP accounts are available to integrate.

[/only]

[only XSIAM CLOUD-RT]

**Note:**
**Note**

[/only]

[only XSIAM]

For certain traditional Palo Alto Networks integrations using data sources, you can select specific log types to ingest for each data source instance. This granular filtering allows you to optimize data consumption and reduce ingestion costs by ensuring only high-value security logs reach the ingestion pipeline. For more information, see [Log type filtering](palo-alto-networks-integrations/log-type-filtering.md). For customers who have not migrated to Cortex XSIAM 3.x, see [Collecting URL and File log types](palo-alto-networks-integrations/collecting-url-and-file-log-types.md).

[/only]

[only XDR]

**Note:**
For certain Palo Alto Networks integrations, you can select specific log types to ingest for each data source instance. This granular filtering allows you to optimize data consumption and reduce ingestion costs by ensuring only high-value security logs reach the ingestion pipeline. For more information, see [Log type filtering](palo-alto-networks-integrations/log-type-filtering.md). For customers who have not migrated to Cortex XDR 5.x, see [Collecting URL and File log types](palo-alto-networks-integrations/collecting-url-and-file-log-types.md).

[/only]

[only AGENTIX]

* Deploy the relevant Palo Alto Networks products, such as NGFW or Prisma Access.
* Hold Super User permissions for your Customer Support Portal (CSP) account.
* After your tenant has been activated, navigate to the **Data Sources & Integrations** page in Cortex AgentiX to configure your integrations.
* All devices and accounts allocated to your CSP accounts are available to integrate.

[/only]

[only XSIAM XDR AGENTIX]

### Supported integrations

Cortex provides specific documentation and configuration steps for each Palo Alto Networks integration. Select an integration from the topics provided below to view its supported ingestion methods and configuration requirements.

[/only]

[only CLOUD-PM]

* Deploy the relevant Palo Alto Networks products.
* Hold Super User permissions for your Customer Support Portal (CSP) account.
* After your tenant has been activated, navigate to the **Data Sources & Integrations** page in Cortex Cloud to configure your integrations.
* All devices and accounts allocated to your CSP accounts are available to integrate.

[/only]

[only CLOUD-RT]

For Palo Alto Networks Integrations there is an option to turn on or off the collection of URL and File log types. For more information, see [Collecting URL and File log types](palo-alto-networks-integrations/collecting-url-and-file-log-types.md).

[/only]

[only CLOUD-PM CLOUD-RT]

### Supported Integrations

Cortex provides specific documentation and configuration steps for each Palo Alto Networks integration. Select an integration to view its supported ingestion methods and configuration requirements.

[/only]
