---
tags:
  - exposure-management
  - cortex-cloud
  - cortex-cloud-runtime
---

# Create a security control

Focus your initial security control creation on high-impact assets and undetected technologies to achieve an optimal level of visibility into your internet-facing environments. Instead of modeling every implemented security measure focus instead on the top ten list of controls that fit the following criteria:

* **High-Impact**: Controls protecting your most critical, internet-facing applications (for example, the Network Gateway Firewall for your primary e-commerce site, the Security Agent solution for your production workloads).
* **High-Noise**: Controls that suppress the largest volume of low-to-medium-priority findings (for example, a host-based firewall that blocks certain ports).

Once you have identified the top ten measures you would like to classify as Security Controls, follow the steps below to manually classify them:

1. Navigate to **Vulnerability & Exposure Management** → **Exposure Management** → **Security Controls** and select **Create Security Control**.
2.  Enter the required details in the **New Security Control** panel. [Learn more](../manually-attested-security-control-taxonomy#manually-attested-security-control-taxonomy) about all the available options for the **Control Category** and **Control Type** fields.

    ![new-sec-con.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-8ce2279e3edfd91a358dc9178c53c22cd603ed77%2F3ac509fb699011fb36622155952cbb059b8f78c263a8c2d9163c3a0d1f2fa153.png?alt=media)
3. Click on the applicable technology **Vendor** from the drop-down list.
4.  Select an **Associated Asset** from the drop-down for all agent-based workloads. As a best practice, associate each control with one or more **Asset Groups**. New assets added to a group will have the Security Control automatically applied to it after the initial **Discovery** period.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Discovery and Security Control application for new and updated assets may experience some latency.</p></div>
5. Select a **Provider** from the drop-down list of cloud service providers.
6. Choose **Associated Networks** when asset-level identification is not possible. Use this option to map controls to on-prem data center subnets or entire cloud VPCs/VNets that you know are protected by a single perimeter control. The network objects are drawn from cloud V-Nets (Azure, EC2, Google).
7. Click Save to complete the **Security Control** creation process.
