---
description: >-
  Investigate Cortex DLP issues, review evidence, and retrieve files that
  triggered rule violations.
tags:
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-xsiam
---

# View the DLP issue card panel

Use the DLP issue card to triage the issue and decide whether to adjust the data-in-motion rule or follow up with the user who triggered the issue.

### Manage the issue

The side panel shows the properties. You can change the following properties directly in the side panel:

* Severity
* Status
* Assignee

The side panel also includes the following read-only properties:

* **Created at** and **Updated at**. When the issue was raised and last updated.
* **Action**. How the rule responded to the file, for example, Prevented (Blocked).
* **Tags**. The tags assigned to the issue, for example, `Security`.
* **Name**
* **Hash**
* **Path**. The full path of the file on the endpoint.
* **Data Volume**
* **Creation Time** and **Modification Time**. When the file that triggered the issue was created and last modified, in the endpoint time zone.
* **Original File Type**. The file type that DLP detects from the file content, for example, `txt`. If Original File Type doesn't match the file name extension, the user might have renamed the file to hide its type. Original File Type appears only when DLP classifies the file. DLP identifies text-based files, such as CSV, source code, and plain text files, by their file extension.

{% hint style="info" %}
A field appears only when it has a value.
{% endhint %}

### Retrieve the file

To get a copy of the file that triggered the issue, select **Retrieve file** under the file **Name** in the side panel. The endpoint must be connected to Cortex.

On endpoints running Cortex agent 9.4 and later, **Retrieve file** returns the file version that triggered the issue, even if the user modified or deleted the original file:

* If the file on the endpoint is unchanged, Cortex retrieves that file.
* If the file was modified or deleted, Cortex retrieves the backup copy that the Cortex agent saved when the issue was raised. The Cortex agent saves a backup copy for issues with the **Block** or **Report** action, and saves each file version separately.
* If the file was modified or deleted and no backup copy is available, the retrieval reports that the file wasn't found.

On earlier agent versions, you can retrieve the file only until it's deleted. If the file was modified, Cortex retrieves the modified file with a hash mismatch error.

By default, the Cortex agent keeps backup copies for up to 186 days. If storage limits are reached sooner, the oldest copies are removed first. After a backup copy is removed, you can retrieve the file only if the original is still unchanged on the endpoint.

### Overview tab

The top of the **Overview** tab shows the description and impact of the issue. Read the description and impact first for a summary of what happened and why it matters. Then use the **Evidence** section to review the details.

<details>

<summary>Evidence</summary>

This section shows a graph of the flow of data from the source IP address and the user to the file and the destination. Use the search and zoom controls to navigate the graph. For file share issues, the graph shows the destination as **File share destination**.

Under the graph, the **Evidence** section shows the following details:

* **Data Profiles**. The data profiles that matched the file content, for example, `Sensitive` or `PCI`.
* **Data Patterns**. The data patterns detected in the file, for example, `Credit Card Number (Mastercard)`. When the file matches more patterns than the card can show, select **+**_**n**_**&#x20;More** to see all of them.
* **Classification Status**. Whether the classification of the file content succeeded.
* **Browser User**. The account linked to the upload. On Google and Microsoft websites with Cortex agent 9.4 and later, this is the account signed in to the browser tab that uploaded the file. On other websites or earlier agent versions, it's the account signed in to the browser, which might not be the account that uploaded the file. Appears only for the web application channel.
* **Destination Channel**. The channel through which the user tried to send the file, for example, `File Share`
* **Profile Indicators**. The masked values in the file that matched the data profile. Select **View Profile Indicators** to see the full list of indicators.

</details>

<details>

<summary>Web Destination</summary>

Appears only for the web application channel. Includes the **URL** that the user tried to upload the file to and the URL **Category**.

</details>

<details>

<summary>File Share</summary>

Appears only for the file share channel. Includes the **Destination path**, which is the network path that the user tried to copy the file to.

</details>

<details>

<summary>Local Applications</summary>

Appears only for the local application channel. Includes the **Process Name**, **Signer**, **Application Name**, and **Application Group Name** of the application that accessed the file.

</details>

<details>

<summary>User Interaction</summary>

Includes the **User Response** to the end-user notification, for example, `Confirm`.

</details>

<details>

<summary>Agent details</summary>

Includes the **Agent ID** of the Cortex agent that raised the issue.

</details>
