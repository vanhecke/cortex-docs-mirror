---
description: Learn about requirements for the Cortex XDR Agent app for iOS.
tags:
  - cortex-xdr-agent-ios-9-4
  - cortex-xdr-agent
---

# Cortex XDR Agent App for iOS Requirements

The Cortex XDR Agent app for iOS has the following requirements.

| Requirement               | Specification                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Operating system versions | This version of Cortex XDR Agent requires iOS 16.0 or later on the mobile device. In general, to determine the minimum Cortex XDR release for a specific operating system, refer to the The Palo Alto Networks Compatibility Matrix.                                                                                                                                                                                                                                     |
| Device permissions        | <p>Device permissions are required for correct operation of the Cortex XDR Agent app.</p><ul><li>Notifications</li><li><p>Location</p><p>(only mandatory for stationary iOS-based devices mapped to a policy that raises events when a device is moved from its designated location)</p></li><li>Background App Refresh (enabled by default. May be off in low power mode)</li><li><p>Camera</p><p>(only required to scan QR codes with the device camera)</p></li></ul> |
| Enable Extensions         | <p>These extensions can be enabled during onboarding. They are optional, and the user controls whether to use them:</p><ul><li>SMS/Call reporting</li><li>Call blocking and identification</li><li>SMS filtering</li></ul>                                                                                                                                                                                                                                               |
| Cortex XDR widget         | When the Network Shield module is not used, use the Cortex XDR widget on the device, to ensure correct app behaviors.                                                                                                                                                                                                                                                                                                                                                    |

{% hint style="info" %}
### Note

If any of the required permissions on the iOS device are turned off, Cortex XDR shows Partially Protected on the Home screen.
{% endhint %}
