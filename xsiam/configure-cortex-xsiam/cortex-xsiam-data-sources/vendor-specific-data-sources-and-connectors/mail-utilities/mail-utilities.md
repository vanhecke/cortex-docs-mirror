---
description: Use Mail Utilities data with Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Mail Utilities

{% hint style="warning" %}
**Important**

This connector is only available for tenants that onboarded after July 26, 2026. For tenants that onboarded before this date, use Marketplace to access the standalone integration. For more information, see [Marketplace](../../../marketplace).
{% endhint %}

Mail Utilities lets you listen to a mailbox and spawn an issue from received email, and send emails including rich HTML and embedded files. It includes the Mail Listener v2 and MailListener - POP3 integrations for fetching mail, and the Mail Sender (New) integration for sending mail.

This connector includes the following sub-capabilities (Marketplace integrations link to PAN DEV for more information):

* [Mail Listener v2](https://xsoar.pan.dev/docs/reference/integrations/mail-listener-v2): Listens to a mailbox and enables incident triggering via e-mail. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Mail Sender (New)](https://xsoar.pan.dev/docs/reference/integrations/mail-sender-new): Send emails implemented in Python with embedded image support. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MailListener - POP3](https://xsoar.pan.dev/docs/reference/integrations/mail-listener---pop3): Listen to a mailbox, enable incident triggering via e-mail. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.

To configure this connector, follow the steps outlined in the configuration wizard.
