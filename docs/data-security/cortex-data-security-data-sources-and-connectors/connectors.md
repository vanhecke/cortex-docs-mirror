# Connectors

Path: Cortex Data Security Documentation > Cortex Data Security Data Sources and Connectors > Connectors
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/cortex-data-security-data-sources-and-connectors/connectors
Products: cortex-data-security
Summary: Configure connectors that collect and enrich data in Cortex Data Security.
Connectors represent the new, strategic approach for integrating third-party services and data sources into Cortex Data Security. A connector consolidates all of a vendor's security capabilities, such as log collection, automation and remediation, and posture management, into a single, uniquely named entry with a guided configuration wizard.

### Benefits of the unified connector experience

This unified approach provides several key benefits:

* **Selective capability onboarding**: For vendors with multiple services, you can choose to enable the full suite at once or select individual **sub-capabilities** (integrations) as needed. Additional capabilities can be enabled later without disrupting your existing configuration.
* **Wizard-driven setup**: The configuration wizard dynamically adjusts its steps based on the specific capabilities you choose to enable for that vendor.
* **Centralized vault credentials**: Authenticate your connectors directly with stored vault credentials instead of manually entering credentials, extending standard platform security across all capabilities.\
  You can configure vault credentials under **Settings** → **Configurations** → **Integrations** → **Credentials**.

### Manage connectors and instances

Cortex Data Security provides a unified table to view and manage all your connectors, data sources, and integration instances. To manage your configurations, navigate to **Settings** → **Data Sources & Integrations**.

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

The configuration workflow depends on the specific connector you are enabling. The transition to the unified experience is designed to support both existing and new customers within a single guide. Each connector topic specifies the license supported. When using a unified connector, you follow a guided wizard within Cortex Data Security.

### Connectivity and capabilities

Unified connectors group vendor functionality into specific security capabilities. Depending on the connector selected and your license and add-ons, the wizard will present options based on the following possible capabilities:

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

Access to specific connectors and their individual sub-capabilities is determined by your tenant license.

Connectors are configured by navigating to **Settings → Data Sources & Integrations → + Add New**.
