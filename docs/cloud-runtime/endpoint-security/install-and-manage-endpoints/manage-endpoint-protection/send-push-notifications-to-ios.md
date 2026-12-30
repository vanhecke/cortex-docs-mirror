# Send push notifications to iOS

Path: Cortex Cloud Runtime Security > Endpoint security > Install and manage endpoints > Manage endpoint protection > Send push notifications to iOS
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/send-push-notifications-to-ios
Products: cortex-cloud-runtime, cortex-cloud
Learn how to send push notifications to an iOS endpoint.

### You can push a notification to the Cortex XDR agent on the iOS device from Cortex Cloud.

Step 1

Navigate to Inventory+Endpoints → All Endpoints and locate the required iOS device or devices.

Step 2

Right-click and select Endpoint Control → Send Push Notification.

Step 3

Select one of the following notifications to send to the agent:

| Notification | Action |
| --- | --- |
| Device Checkup | When the App user taps the received notification, the Cortex Cloud app will open on the device, ready to perform the checkup.Tap Perform Check Up to initiate a device checkup. |
| Verify App Permissions | If the Phone permissions are not set correctly for full protection, the user is instructed to allow permission.The App user must tap Open Permissions Wizard from the iOS device Home screen and follow the wizard to enable and allow the required settings for full protection. |
| Custom message | Admin can send a message with a header and body text to designated Cortex Cloud App users. The App user will receive this textual message. |
