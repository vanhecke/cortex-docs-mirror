# SAP

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > SAP
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/sap/sap
Products: cortex-xsiam
Summary: Use SAP data in Cortex XSIAM, including BTP, C4C, and IAM.
> **Warning:** **Important**
>
> **Warning:** This connector is only available for tenants that onboarded after July 26, 2026. For tenants that onboarded before this date, use Marketplace to access the standalone integration. For more information, see [Marketplace](../../../marketplace.md).

Integrate with SAP services to manage employee lifecycle identity operations and to collect audit log events for security monitoring and compliance. SAP - IAM executes get and disable operations for employee lifecycle processes, SAP BTP (Business Technology Platform) collects audit log events from SAP's cloud platform, and SAP Cloud for Customer (C4C) collects audit events from SAP's CRM solution via the OData Analytics API.

This connector includes the following sub-capabilities (Marketplace integrations link to PAN DEV for more information):

* [SAPBTP](https://xsoar.pan.dev/docs/reference/integrations/sapbtp): SAP Business Technology Platform (BTP) is a cloud platform for building, integrating, and extending enterprise applications with data, analytics, AI, and automation. This sub-capability is available with any active Cortex XSIAM license.
* [SAPCloudForCustomerC4C](https://xsoar.pan.dev/docs/reference/integrations/sap-cloud-for-customer-c4-c): Integrates with SAP Cloud for Customer (C4C) and collects audit events via its OData Analytics API to boost security monitoring and compliance. This sub-capability is available with any active Cortex XSIAM license.
* [SAP-IAM](https://xsoar.pan.dev/docs/reference/integrations/sap-iam): Integrate with SAP's services to execute CRUD operations for employee lifecycle processes. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.

To configure this connector, follow the steps outlined in the configuration wizard.
