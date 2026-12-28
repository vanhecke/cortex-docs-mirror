---
tags:
  - cortex-xdr-agent-ios-9-4
  - cortex-xdr-agent
---

# Release Notes for Cortex XDR Agent App for iOS

#### Cortex XDR agent App for iOS Version 9.4.1

The following table describes the enhancements in this release of the Cortex XDR agent iOS app.

| Feature                         | Description                                                                                                                                                          |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Policy name on the About screen | The **About** screen now shows the name of the policy applied to the device. This helps support and help desk teams confirm which policy is in effect on the device. |
| Addressed issues                | Fixed an issue where the app might show a blank screen and close when reopened after some time in the background.                                                    |

#### Cortex XDR agent App for iOS Version 9.4

The following table describes the enhancements in this release of the Cortex XDR agent iOS app.

| Feature                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Secure QR code scanning | Avoid phishing sites hidden behind QR codes by checking a link before it opens. Scan a code with the in-app camera or from a saved image, and the app follows the link's redirects and warns you about malicious or phishing destinations before your browser loads them. The app shows the verdict for the last URL in the redirection chain. If a URL in the chain is malicious, the app stops checking and doesn't follow any further redirects. |
| Addressed issues        | <ul><li>Fixed an issue where jailbreak detection alerts might not reach the tenant.</li><li>Fixed an issue where an app was not blocked when the case of its Bundle ID did not match the entry in the <strong>Blocked Bundle IDs</strong> list. Matching is now not case-sensitive.</li></ul>                                                                                                                                                       |

#### Known Issues

The following table describes known issues in the Cortex XDR agent iOS app.

| Feature                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| N/A                     | The Cortex XDR agent app for iOS is not available when the Apple App Store is accessed from the People's Republic of China.                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Network Shield module   | Automatic registration, facilitated by providing the `distributionID` in the payload configuration profile for network filtering, is only supported in iOS version 17 or higher.                                                                                                                                                                                                                                                                                                                                                                   |
| Safari Safeguard module | <p>For Cortex XDR apps earlier than version 8.5.0, an issue in iOS versions 17.4 and higher causes the Cortex XDR agent's Safari Safeguard module, and anything based on Safari Web Extensions, to stop working after a short period of time. Apple has confirmed the issue, but a complete fix resolving the issue has not been released yet.</p><p>Cortex XDR 8.5.0 includes a fix with a workaround for the issue that Apple introduced in iOS 17.4. With this fix, Safari Safeguard is now expected to work on all supported iOS versions.</p> |
