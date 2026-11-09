---
description: >-
  Create rules that control sensitive data as it moves between systems and
  devices.
---

# Create data-in-motion rules

You can create data-in-motion policies to identify, control, and protect sensitive information as it moves across networks, between systems, or to devices.

Each rule defines an action- **Allow**, **Block**, or **Report** - from a specified source to a destination: a web application, a local application, a USB device, or a network file share. Rule conditions must include the channel destination, [data profile](https://app.gitbook.com/s/HfNuZNmWlqy9Bl7fETmL/data-security/data-classification/how-to-disable-and-enable-data-profiles-in-cortex-data-classification), and type of data being accessed or moved. You can also configure responsive user dialogs for enforced events, which can be customized per rule.

To create a data-in-motion rule:

1. In **Modules** → **Data Security** → **Endpoint Data-in-Motion Rules** → **Data-in-Motion Rules,** click **Create New Rule**.
2. On the **General** page:
   1. Enter a unique name and description.
   2. Choose the **Action** to implement when the rule criteria are met, such as blocking the transfer or notifying relevant parties.
   3.  Select the **Action for Partial Classification** to implement when partial classification occurs. Partial classification refers to a situation in which the classification process is incomplete, such as due to a timeout or a classification failure.\\

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong>: The <strong>Action for Partial Classification</strong> option appears in the rule but is greyed out and has no effect.</p></div>
   4.  Select the **Severity** of the rule you are creating.

       The **Informational** action enables logging an activity without interfering with the user’s workflow.
   5. Enter a **Raised Issue Name** to use for the issue resulting from policy breaches.
   6. Select to **Disable/Enable Rule** as required.
3. On the **Context & Data** page:
   1.  For **Source**, select the Custom Web Application Groups.

       The source is the origin of the data, whether it resides on a local drive (such as a PDF on a laptop) or within a web application (such as a file in OneDrive).

       Without a defined source, this rule applies to every file by default. You can make the policy more targeted by selecting a specific source.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Third-party application behaviour:</p><ul><li>When a file upload is blocked, the local application may display its own generic error message in response to the DLP restriction. In similar cases, some third-party applications might still proceed by sending a dummy file or an error placeholder instead of the actual data.</li></ul></div>
   2. For **Destination**, select the relevant Application Groups. See the earlier instructions for creating endpoint application groups.
      * **Web app channel**
        * **Web application groups:** Select the web application groups to use as the destination for this rule. The rule applies when a user uploads a file to a web application in one of these groups.\
          Selecting **Allow corporate accounts users to upload** excludes uploads from corporate accounts from this rule. The rule doesn't block or report these uploads, and doesn't create issues for them. Other rules that don't use this option still apply. The option applies to web applications only and requires **Corporate Account Domain** in the endpoint DLP settings. To identify the account, DLP uses the account signed in to the browser tab that uploads the file (Cortex agent 9.4 and later). If the tab account isn't available, DLP uses the account signed in to the browser.
      * **Local app channel**
        * **Local application groups:** Select the local application groups to use as the destination for this rule. The rule applies when a user uploads or opens a file in a local application in one of these groups.
      * **USB channel:** Select **File Write/Copy to USB** to enforce the rule on the USB device.
      * **File share channel:** Select **File Write/Copy to Network Drive** to enforce the rule on files written to network file shares. The rule applies to all network file shares.
   3.  For **Data Scope**, select the relevant [Data Profile](https://app.gitbook.com/s/HfNuZNmWlqy9Bl7fETmL/data-security/data-classification/how-to-disable-and-enable-data-profiles-in-cortex-data-classification).

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><ul><li>To maximize data security, if you use Microsoft Purview for extensive manual and automated file classification tagging and are looking to integrate those labels directly with the DLP policies to trigger protective actions based on a file's sensitivity, refer to <a href="https://app.gitbook.com/s/HfNuZNmWlqy9Bl7fETmL/data-security/data-classification/how-to-use-information-protection-labels-in-cortex-data-security">How to use information protection labels in Cortex Cloud Data Security</a>.</li><li><p>A data profile can require a minimum number of occurrences of a data pattern. A file matches only when the pattern appears at least that many times. For example, with a minimum of 10, a file that contains nine credit card numbers doesn't match. Use a minimum to focus rules on files that hold sensitive data in volume.</p><p>If an endpoint doesn't support a minimum number of occurrences, it skips that condition. In a condition that uses AND, the data profile then doesn't match on that endpoint.</p></li></ul></div>
4. On the **Target** page:
   *   For **Rule Target**, select the endpoints to which this rule will apply.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Distribution of the Endpoint DLP package is restricted to agents assigned to the data-in-motion policy. This ensures that only endpoints requiring DLP functionality are affected, rather than all eligible endpoints in the tenant.</p></div>
5.  On the **User Interaction** page, set up the dialog that users see when this rule is enforced.

    1. **End-user dialog**
       * Turn **End User Dialog** on to show users a dialog when the rule is enforced, or off to enforce the rule without telling them.
       * In **Title**, enter the dialog title.
       * In **Body**, enter the message users see. To go back to the built-in text, select **Use Default Message**.
       * (Optional) In **Admin Email Link**, enter an administrator email address. Users can use it to contact your team from the dialog.
       * In **Dialog Confirm Button Label**, enter the text for the button that closes the dialog. This field is required. The default is **Confirm**.
    2. **Reporting mismatch**
       * Turn **Reporting Mismatch (FP)** on to let users report that the rule flagged their file by mistake (a false positive). Leave it off if users shouldn't report mistakes from the dialog.
       * To ask users why they think the detection is wrong, select **Show reason free text area**.
       * In **Reporting Mismatch - Default Text**, enter the prompt users see, or select **Use Default Message**.
       * To make users enter a reason before they submit, select **Make this field mandatory**.
    3. **Rule override**
       * Turn **Rule Override** on to let users override a **Block** action and retry the file transfer. The user's response is recorded in the issue. Leave it off to always enforce the block.
       * To ask users why they need the transfer, select **Show justification free text area**.
       * In **Rule Override - Default Text**, enter the prompt users see, or select **Use Default Message**.
       * To make users enter a justification before they override, select **Make this field mandatory**.
    4. **Preview**
       * Under **Preview the End-User Dialogs**, select **Local applications dialog** or **Web browser dialog** to see what users will see.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong>: When DLP blocks a transfer, the end-user dialog shows the full network path that the user tried to copy or save the file to.</p></div>
6. Click **Next** to create the rule.
7. From the **Data-In-Motion Rules** table, click **Save** or move the rule down to change its priority, then click **Save**.

#### Rule priority in Cortex XSIAM

Cortex processes these rules sequentially from top to bottom. To ensure the correct outcome, place **Allow** rules above **Block** rules.

As soon as a first match is found for a data movement event, that rule's action is applied, and no other rules are evaluated for that specific event. Each matched event creates an **Issue**, and the total number of issues appears as **Hits** in the rules table.

Modify rule priority by dragging rules. If a conflict arises while setting a rule's priority, for example, if another user updates the policy simultaneously, Cortex saves the rule as a draft to prevent loss of your work.

#### Example: Creating a data-in-motion rule

An employee at Company X sends an attachment containing financial information to another employee's personal email address. This action violates the company’s data handling policy.

To help prevent this, you can create a data-in-motion rule with the following configuration:

| Field                                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Example user input                                                                   |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **Rule Name**                        | Provide a descriptive name for easy referencing.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Prevent Financial Data Transfer                                                      |
| **Action**                           | Specifies how data movement is controlled. Possible actions are: Block, Allow, or Report.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Block                                                                                |
| **Severity**                         | Choose the severity level that the Issue will trigger. Possible options are: Critical, High, Medium, Low, Informational.                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | High                                                                                 |
| **Raised Issue Name**                | The name appears on the Issues page when filtering for Endpoint DLP Issues.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Blocked Financial File Transfer                                                      |
| **Source**                           | The web application group the data transfer originates from. You can create and manage these custom groups to suit your preferences.                                                                                                                                                                                                                                                                                                                                                                                                                                                     | drive.google                                                                         |
| **Destination**                      | Choose where the data is moving to. Possible options are: None, Any, Specific web application group.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Web Application Group                                                                |
| **Local Application Groups**         | Select apps through which users might transfer sensitive data.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Zoom, Slack, TeamViewer, and WhatsApp.                                               |
| **File Write/Copy to USB**           | Select to apply the rule to files that users copy or save to a connected USB storage device.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |                                                                                      |
| **File Write/Copy to Network Drive** | <p>Select to apply the rule to files that users copy or save to a network file share. This includes shared folders and mapped network drives on Windows, and SMB and NFS mounts on macOS. The rule applies to all network file shares.<br><strong>Note:</strong> you can't select specific shares.</p>                                                                                                                                                                                                                                                                                   |                                                                                      |
| **Data Profile**                     | <p>Data profiles are templates that define the sensitive data to detect. Select the data profile that the rule applies to. A data profile condition can require a minimum number of occurrences of a data pattern. For example, a condition can require at least 10 credit card numbers before a file matches. A file with fewer occurrences doesn't match that condition.</p><p>For more information, see <a href="../../../cloud-security/cortex-cloud-data-classification/how-to-create-and-validate-a-custom-data-profile">How to create and validate a custom data profile.</a></p> | Predefined data profiles include PHI, credit card numbers (CCN), Financial, and PII. |

{% hint style="warning" %}
**Important:** If an endpoint's classification engine doesn't support a minimum number of occurrences, it skips that condition. In a condition that uses AND, the data profile doesn't match on that endpoint.
{% endhint %}
