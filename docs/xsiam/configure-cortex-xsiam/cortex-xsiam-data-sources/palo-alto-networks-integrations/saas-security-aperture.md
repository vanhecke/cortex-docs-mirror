# SaaS Security (Aperture)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Palo Alto Networks integrations > SaaS Security (Aperture)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/saas-security-aperture
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/palo-alto-networks-integrations/saas-security-aperture
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam, data-ingestion
Summary: Configure SaaS Security data for Cortex XSIAM.

> **Warning:** **Important**
>
> **Warning:** This connector is only available for tenants that onboarded after July 26, 2026. For tenants that onboarded before this date, use Marketplace to access the standalone integration. For more information, see [Marketplace](../../marketplace.md).

SaaS Security is an integrated CASB (Cloud Access Security Broker) solution that scans and analyzes your assets, applies Security policy to identify exposures, external collaborators, risky user behavior, and sensitive documents, and helps stop threats to sensitive information, users, and resources. Use this connector to collect events and fetch issues from the SaaS Security platform and to run remediation actions against assets.

This connector includes the following sub-capabilities (Marketplace integrations link to PAN DEV for more information):

* [SaaS Security Event Collector](https://xsoar.pan.dev/docs/reference/integrations/saas-security-event-collector): Palo Alto Networks SaaS Security Event Collector integration for XSIAM. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex XDR license.
* [SaasSecurity](https://xsoar.pan.dev/docs/reference/integrations/saas-security): SaaS Security API is a cloud-based service that you can connect directly to your sanctioned SaaS applications using the cloud app's API to provide data classification, sharing and permission visibility, and threat detection. This Content Pack provides insights into risks posed by data exposure and policy violations and enables you to use Cortex XSIAM to effectively manage the incidents discovered by SaaS Security API. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

To configure this connector, follow the steps outlined in the configuration wizard.
