---
description: >-
  Configure Cortex XSIAM host firewall policies to control endpoint network
  traffic.
tags:
  - cortex-xsiam
---

# Host firewall

The Cortex XSIAM host firewall enables you to control communications on your endpoints. To use the host firewall, you set rules that allow or block traffic on the devices and apply them to your endpoints using host firewall policy rules. Additionally, you can configure different sets of rules based on the current location of your endpoints - within or outside your organization's network. The Cortex XSIAM host firewall rules leverage the operating system firewall APIs and enforce these rules on your endpoints, but not your Windows or Mac firewall settings.

The following apply Cortex XSIAM host firewall policy rules on your endpoints:

| Platform | Requirements and Limitations                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Windows  | <ul><li>By default, Cortex firewall is disabled and Windows firewall has control. Enforcing Cortex firewall rules will take control away from Windows Firewall, and Windows firewall rules will no longer apply.</li><li>It is recommended to disable the windows firewall on endpoints running Windows 7 SP1 before applying the Cortex XSIAM host firewall profile.</li></ul>                                                                                                   |
| Mac      | <ul><li>After you disable or remove the Cortex XSIAM host-firewall policy on the endpoint, the system firewall on the endpoint is disabled.</li><li><p>You cannot configure the following Mac host firewall settings with the Cortex XSIAM host firewall.</p><ul><li><code>Automatically allow built-in software to receive incoming connections.</code></li><li><code>Automatically allow downloaded signed software to receive incoming connections.</code></li></ul></li></ul> |
| Linux    | Not supported.                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
