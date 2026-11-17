---
description: Configure Palo Alto Networks Prisma for Cortex XSIAM.
tags:
  - cortex-xsiam
  - data-ingestion
---

# Palo Alto Networks Prisma

{% hint style="warning" %}
**Important**

This connector is only available for tenants that onboarded after July 26, 2026. For tenants that onboarded before this date, use Marketplace to access the standalone integration. For more information, see [Marketplace](../../../marketplace).
{% endhint %}

Integrate with Palo Alto Networks Prisma Access to monitor the status of the service and take actions, and with Prisma SASE (Strata Cloud Manager) to view or make changes to Prisma Access configurations. Also dynamically retrieve the egress IPs that Prisma Access uses to reach the internet and SaaS apps for use as a threat intelligence feed.

This connector includes the following sub-capabilities (Marketplace integrations link to PAN DEV for more information):

* [Palo Alto Networks - Prisma SASE](https://xsoar.pan.dev/docs/reference/integrations/palo-alto-networks---prisma-sase): This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Prisma Access](https://xsoar.pan.dev/docs/reference/integrations/prisma-access): Integrate with Prisma Access to monitor the status of the Service, alert and take actions. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, or Cortex AgentiX license.
* [Prisma Access Egress IP feed](https://xsoar.pan.dev/docs/reference/integrations/prisma-access-egress-ip-feed): Dynamically retrieve and add to allow list IPs Prisma Access uses to egress traffic to the internet and SaaS apps. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

To configure this connector, follow the steps outlined in the configuration wizard.
