# Cortex XDR Agent App for iOS Requirements

Path: Cortex XDR Agent iOS Guide > Get Started > Cortex XDR Agent App for iOS Requirements
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent-ios-guide/9.4/readme/cortex-xdr-agent-app-for-ios-requirements
Products: cortex-xdr-agent-ios-9-4, cortex-xdr-agent
Summary: Learn about requirements for the Cortex XDR Agent app for iOS.
The Cortex XDR Agent app for iOS has the following requirements.

- Operating system versions: This version of Cortex XDR Agent requires iOS 16.0 or later on the mobile device. In general, to determine the minimum Cortex XDR release for a specific operating system, refer to the The Palo Alto Networks Compatibility Matrix.
- Device permissions: Notifications
- Device permissions: Location
(only mandatory for stationary iOS-based devices mapped to a policy that raises events when a device is moved from its designated location)
- Device permissions: Background App Refresh (enabled by default. May be off in low power mode)
- Device permissions: Camera
(only required to scan QR codes with the device camera)
- Enable Extensions: SMS/Call reporting
- Enable Extensions: Call blocking and identification
- Enable Extensions: SMS filtering
- Cortex XDR widget: When the Network Shield module is not used, use the Cortex XDR widget on the device, to ensure correct app behaviors.

> **Note:** ### Note
>
> **Note:** If any of the required permissions on the iOS device are turned off, Cortex XDR shows Partially Protected on the Home screen.
