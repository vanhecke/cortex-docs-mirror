---
description: Configure SaaS Security data for Cortex XSIAM.
tags:
  - cortex-xsiam
  - data-ingestion
---

# SaaS Security (Aperture)

{% hint style="warning" %}
**Important**

This connector is only available for tenants that onboarded after July 26, 2026. For tenants that onboarded before this date, use Marketplace to access the standalone integration. For more information, see [Marketplace](../../marketplace).
{% endhint %}

SaaS Security is an integrated CASB (Cloud Access Security Broker) solution that scans and analyzes your assets, applies Security policy to identify exposures, external collaborators, risky user behavior, and sensitive documents, and helps stop threats to sensitive information, users, and resources. Use this connector to collect events and fetch issues from the SaaS Security platform and to run remediation actions against assets.

This connector includes the following sub-capabilities (Marketplace integrations link to PAN DEV for more information):

* [SaaS Security Event Collector](https://xsoar.pan.dev/docs/reference/integrations/saas-security-event-collector): Palo Alto Networks SaaS Security Event Collector integration for XSIAM. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex XDR license.
* [SaasSecurity](https://xsoar.pan.dev/docs/reference/integrations/saas-security): SaaS Security API is a cloud-based service that you can connect directly to your sanctioned SaaS applications using the cloud app's API to provide data classification, sharing and permission visibility, and threat detection. This Content Pack provides insights into risks posed by data exposure and policy violations and enables you to use Cortex XSIAM to effectively manage the incidents discovered by SaaS Security API. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

To configure this connector, follow the steps outlined in the configuration wizard.
