---
description: Scan QR codes and check the links they contain before you open them.
tags:
  - cortex-xdr-agent-ios-9-4
  - cortex-xdr-agent
---

# Scan QR Codes before Opening Links

The Cortex XDR app can check the link in a QR code before you open it. The link is diagnosed with the same Palo Alto Advanced URL Filtering engine that is used by the **Validate URL with Cortex XDR** option. If the link redirects to other URLs, Cortex XDR follows up to five redirects and checks the URLs in the redirection chain. If a URL is malicious, Cortex XDR stops and doesn't check any further redirects.

{% hint style="info" %}
### Note

* To scan with the device camera, the Cortex XDR app must have access to the camera. You can scan a QR code from an image in your photo gallery without camera access.
* The Cortex XDR app must be registered and connected to the network to check a link.
{% endhint %}

To scan a QR code and check its link:

1.  In the Cortex XDR app, tap **Scan QR**.

    On iOS 18 or later, you can also add the **Secure QR Scan** control to Control Center and start a scan from there.
2. Scan the QR code with the camera, or tap **Upload from gallery** and select an image of the QR code.
3.  Review the **Scan Result**.

    | Result             | Description                                                                                                                        |
    | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
    | **Benign URL**     | No URL in the redirection chain is malicious, and the link is benign.                                                              |
    | **Malicious URL**  | At least one URL in the redirection chain is detected as malware, phishing, command and control, ransomware, or scanning activity. |
    | **Suspicious URL** | The verdict is neither benign nor malicious, such as grayware or unknown. The app recommends that you don't open the link.         |

    To view each URL in the redirection chain, tap the URL.
4. To open a benign link in your default browser, tap **Open URL**. Otherwise, tap **Done**.
