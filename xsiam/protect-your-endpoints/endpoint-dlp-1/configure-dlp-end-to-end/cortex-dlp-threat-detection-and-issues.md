---
description: >-
  Investigate Cortex DLP issues in Cortex XSIAM triggered by data-in-motion rule
  violations and sensitive data exfiltration attempts.
---

# Cortex DLP threat detection and issues

The Cortex DLP module prevents sensitive data exfiltration. If instances of data-in-motion rules have been violated, a DLP issue is generated. To view the DLP Issues, go to **Data Security** → **Data Security Issues** → **Threats**. The **Detection Method** is set to DLP.

DLP issues provide visibility into instances where [data-in-motion rules](..#create-data-in-motion-rules) have been violated.

From **Data Security** → **Data Security Issues** → **Threats**, you can view the DLP issues. The **Detection Method** is set to DLP.

{% hint style="info" %}
### Note

Access to this page is restricted to users with the roles: Data Security Admin, Instance Administrator, and Account Admin.
{% endhint %}

The parameters configured during rule creation are shown as issue attributes on this page. These include:

* **Name**: Taken from the **Raised Issue Name** field defined when creating the rule.
* **Severity**: The assigned severity level of the Issue.
* **Description**: The predefined description from the rule.
* **Detection method**: When an issue arises from a data-in-motion rule violation, its **Detection Method** is **DLP**.
* **Action**: How the rule responded to the issue: **Prevented (Blocked)**, **Allow**, or **Report**.

{% hint style="info" %}
### Note

If the default action configured in **Endpoint DLP Settings** is set to **Block file movement (fail-close)**, an issue is raised where the assigned severity is set to low, and includes the **Name** Data movement blocked by Endpoint DLP default action
{% endhint %}

**View the DLP issue card panel**

Click a DLP issue to open the DLP security card, where you can investigate the issue, take any required actions, and view remediation suggestions.

From the three-dot menu, you can open the issue in a new tab, copy the issue URL, retrieve the file, or view raw data (JSON).

Some other important actions:

* **Retrieve File**: From the asset card, click <img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-9534f1ee31f1a8751a0fb0f662578180bf73e338%2F97c719ce63b9056ce450d5238a1768931c58170d844ae516aa0147e042afa5aa.jpg?alt=media" alt="Image_20-01-2026_at_10_16.jpeg" data-size="line"> to obtain a copy of the file that triggered the security alert.

{% hint style="info" %}
### Note

For **Prevented (Blocked)** and **Report** issues on endpoints running Cortex agent 9.4 and later, **Retrieve File** returns the file version that triggered the issue, even if the user modified or deleted the original file:

* If the original file is unchanged, Cortex retrieves the original file.
* If the original file was modified or deleted, Cortex retrieves the backup copy that the Cortex agent saved when the issue was raised.
* If neither file is available, for example because the backup copy was removed by retention limits, the retrieval reports that the file was not found.

The endpoint must be connected to Cortex to retrieve a file.

For **Allow** issues and earlier agent versions, files remain available for retrieval only until they are deleted. A modified file is retrieved with a hash mismatch error.

For more information, see File retrieval for Block and Report issues.
{% endhint %}

* Click <img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-0a65872034d34d225ad43942a3f8674ba4ac4203%2F2fb16d6f22f1891d6b64f8385088a354388308e42bb3e8c94fccb2b07cac373e.jpg?alt=media" alt="Image_22-01-2026_at_16_43.jpeg" data-size="line"> to open the related rule that triggered the issue.

At the top of the card, you can view information about the issue, including the severity, detection tags, category, and detection method. In the tabs, you can see more information about the cause of the issue, take any required actions, and view remediation suggestions.

You can also see the details of the user who logged into the browser.

<details>

<summary>Overview</summary>

Displays a description of the issue and provides key information, such as the assignee, status, action taken, and the time that the issue was created and updated.

You can also see the following:

*   **Evidence**: which includes data classification details such as **Data Profiles**, **Data Patterns**, **Classification Status,** and **Profile Indicators**.

    Click the **Profile Indicators** link to view the list of sensitive data contained in the file.

    The graph enables you to view information on the relevant file and logged-in user details. For file share issues, the graph shows the destination as **File share destination**.
* **File**, which includes the **Name**, **Hash**, **Path**, **Data Volume**, **Creation Time**, **Modification Time**, and **Original File Type** of the file. A field appears only when a value is available.
  * **Path** shows the full path of the uploaded file.
  * **Creation Time** and **Modification Time** show when the file was created and last modified, in the endpoint's time zone.
  * **Original File Type** shows the file type that DLP detects from the file content, regardless of the file name extension. Use this field to identify files whose extension was changed to hide the real file type. For more information, see [True-file type detection](../cortex-data-loss-prevention-dlp-module-overview/true-file-type-detection).
  * To see **Creation Time**, **Modification Time**, and **Original File Type**, the endpoint must run Cortex agent 9.4 or later.
* **Local Applications**, which include **Process Name**, **Signer**, **Application Name**, and **Application Group Name**.
* **File Share**, which includes **Destination path**: the network path that the user tried to copy the file to. This section appears only for issues on the file share channel.
* **User Interaction**, which includes **User Response**.

</details>

<details>

<summary>War Room</summary>

A comprehensive collection of all investigation actions, artifacts, and collaboration. It is a chronological journal of the issue investigation. For information, see [Use the War Room in an investigation](../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/use-the-war-room-in-an-investigation).

</details>

<details>

<summary>Work Plan</summary>

A visual representation of the running playbook that is assigned to the issue. For more information, see [Use the Work Plan in an investigation](../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/use-the-work-plan-in-an-investigation).

</details>
