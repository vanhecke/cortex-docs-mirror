---
description: Use BMC Automation and Collection data with Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Box Automation and Collection

{% hint style="warning" %}
**Important**

This connector is only available for tenants that onboarded after July 26, 2026. For tenants that onboarded before this date, use Marketplace to access the standalone integration. For more information, see [Marketplace](../../../marketplace).
{% endhint %}

Manage Box users and collect events from Box's logs. Authentication is handled via JSON Web Tokens (JWT) using a Box custom app with Server Authentication.

This connector includes the following sub-capabilities (Marketplace integrations link to PAN DEV for more information):

* [Box v2](https://xsoar.pan.dev/docs/reference/integrations/box-v2): Manage Box users. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [BoxEventsCollector](https://xsoar.pan.dev/docs/reference/integrations/box-events-collector): Collect events from Box's logs. This sub-capability is available with any active Cortex XSIAM license.

To configure this connector, follow the steps outlined in the configuration wizard.
