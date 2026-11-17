---
description: >-
  Configure Endpoint DLP settings to protect sensitive data on managed
  endpoints.
tags:
  - cortex-xdr
  - cortex-xsiam
---

# Configure endpoint DLP settings

Configure the endpoint DLP settings to manage your organization's DLP policies.

1. In **Default Actions & Thresholds**, there are two parts.
   1.  **Data-in-motion default action and threshold configurations**:

       Select the fallback policy for instances when the DLP process fails or times out:

       * **Allow file movement (fail-open)**: Allows the file transfer, preventing service interruption.
       *   **Block file movement (fail-close)**: Blocks the file transfer.

           <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><ul><li>When a fail-close action occurs, the system creates a <strong>Data movement blocked by Endpoint DLP fail-close action</strong> issue.</li><li>The fail-close default action also applies to files written to network file shares.</li></ul></div>
   2.  **Auto disablement of rule threshold**

       This setting refers to rule suppression. When the number of hits exceeds the set number, the rule is disabled.

       Click **Reset** to revert to the default threshold as configured in the system.

       If a rule was suppressed, you can view details in **Settings** → **Management Audit Logs**.
2. For **Corporate Account Domain**, enter the email domains that your organization's accounts use, such as `example.com`. Each domain must exactly match the part of the account after the `@`, so add subdomains separately.
3. **Cortex Data Security Extension (Web DLP Channel)**: This option lets you manage browser extension installation and removal. Configure Chrome and Edge separately using one of the two modes. By default, MDM deploys the extension to selected endpoints. See the earlier instructions for installing the DLP browser extension.
   *   **MDM**: This default option distributes and installs the extension using a supported management tool, such as Microsoft Intune for Windows or JAMF for macOS.

       After installation, the agent communicates with the extension to activate endpoint DLP.
   *   **Forced activation (by XDR)**: This option installs a missing browser extension automatically. The endpoint must be associated with a domain.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><ul><li>The agent does not force-install the extension if MDM already manages it on the endpoint.</li><li>The XDR agent force-installs the extension on managed and unmanaged browsers. If a browser later becomes organization-managed, redeploy the extension through the central management console.</li></ul></div>
   *   **Disable**: The extension is disabled.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>With MDM, the extension is user-managed. Cortex does not remove an installed MDM extension. It only disables communication with the DLP extension.</p></div>
4.  In the **End User Dialog** section, add the default pop-up message for these events:

    *   **Enable User Interaction**

        <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>You can specify the end-user message per rule.</p></div>
    * **Reporting Mismatch (FP)**
    * **Rule Override**

    For each option, enter the default text to display in the end-user dialog.

    * In the **Title**, enter the default dialog name.
    * In the **Body**, enter the dialog message. You can use the system default text. This also applies to **Reporting Mismatch** and **Rule Override**.
    * In the **Admin Email Link** field, enter the default admin email to include in the body.
    * In the **Dialog Main Button Label**, enter the text for the button that closes the window.

{% hint style="info" %}
### Note

When DLP blocks a transfer to a network file share, the end-user dialog box shows the full path where you tried to copy the file.
{% endhint %}
