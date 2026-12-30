# Release Notes for Cortex XDR App for Android

Path: Cortex XDR Agent Android Guide > Release Notes for Cortex XDR App for Android
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent-android-guide/9.4/release-notes-for-cortex-xdr-app-for-android
Products: cortex-xdr-agent
Release notes for Cortex XDR agent app for this Android release.

## Features Introduced in Cortex XDR App for Android

This release contains the following updates:

#### Cortex XDR agent App for Android Version 9.4

This release includes the following new features:

* **Improved malicious Android apps blocking capabilities**: Stop users from interacting with Android apps that Cortex XDR agent has detected as malicious. On devices under mobile device management (MDM), the agent hides the app, ending its processes and removing its icon from the launcher; on unmanaged devices, it pushes the app to the background.
* **Secure QR code scanning**: Avoid phishing sites hidden behind QR codes by checking a link before it opens. Scan a code with the in-app camera or from a saved image, and the app follows the link's redirects and warns you about malicious or phishing destinations before your browser loads them. The app shows the verdict for the last URL in the redirection chain. If a URL in the chain is malicious, the app stops checking and doesn't follow any further redirects.
* **Report false positive detections**: Android users can now report a false positive from the App Info screen. This sends the app details to an administrator for review. On MDM-managed devices, if the administrator allowlists the app, it is unblocked automatically.
