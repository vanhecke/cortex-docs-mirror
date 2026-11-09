---
description: >-
  Investigate Cortex DLP issues, review evidence, and retrieve files that
  triggered rule violations.
---

# View the DLP issue card panel

### View the DLP issue card panel

To investigate a DLP issue, select the issue in the issues table. The DLP issue card opens with the details you need to triage the issue, take action, and fix the rule or user behavior that caused it.

The header of the DLP issue card shows the issue name, issue ID, domain (**DATA**), detection method (**DLP**), and how long the issue has been open. The header also includes the following tabs:

* **Overview**
* **Resolution**
* **Issue Info**
* **War Room**
* **Work Plan**

#### Manage the issue

The side panel of the DLP issue card shows the issue properties. Change the following properties directly in the side panel:

* **Severity**
* **Status**
* **Assignee**

The side panel also shows the following read-only properties:

* **Created at** and **Updated at**. When the issue was raised and last updated.
* **Action**. How the rule responded to the file, for example **Prevented (Blocked)**.
* **Tags**. The tags assigned to the issue, for example **PANW/Data Loss Prevention**.

#### Retrieve the file

To get a copy of the file that triggered the issue, select **Retrieve file** under the file **Name** in the side panel.

{% hint style="info" %}
For **Prevented (Blocked)** and **Report** issues on endpoints that run Cortex agent 9.4 and later, **Retrieve file** returns the file version that triggered the issue, even if the user modified or deleted the original file:

* If the original file is unchanged, Cortex retrieves the original file.
* If the original file was modified or deleted, Cortex retrieves the backup copy that the Cortex agent saved when the issue was raised.
* If neither file is available, for example because the backup copy was removed by retention limits, the retrieval reports that the file was not found.

The endpoint must be connected to Cortex to retrieve a file.

For **Allow** issues and earlier agent versions, files remain available for retrieval only until they're deleted. A modified file is retrieved with a hash mismatch error.

For more information, see File retrieval for Block and Report issues.
{% endhint %}

<details>

<summary>Overview</summary>

The **Overview** tab shows what data left, or tried to leave, the endpoint, who sent the data, and where the data was going.

**Issue summary**

The top of the **Overview** tab shows the issue name, the endpoint name, and the name of the user who was signed in to the endpoint.

**Evidence**

The **Evidence** section shows a graph of the flow of data, from the source IP address and the user to the file and the destination. Use the search and zoom controls to navigate the graph. For file share issues, the graph shows the destination as **File share destination**.

Under the graph, the **Evidence** section shows the following details:

* **Data Profiles**. The data profiles that matched the file content, for example, **Sensitive** or **PCI**.
* **Data Patterns**. The data patterns detected in the file, for example, **Credit Card Number (Mastercard)**. When the file matches more patterns than the card can show, select **+**_**n**_**&#x20;More** to see all of them.
* **Classification Status**. Whether the classification of the file content succeeded.
* **Browser User**. The account that was signed in to the browser. Appears only for the web application channel.
* **Destination Channel**. The channel through which the user tried to send the file, for example, **Web Application**.
* **Profile Indicators**. The masked values in the file that matched the data profile. Select **View Profile Indicators** to see the full list of indicators.

**Web Destination**

Appears only for the web application channel. Includes the **URL** that the user tried to upload the file to and the URL **Category**.

**File Share**

Appears only for the file share channel. Includes the **Destination path**, which is the network path that the user tried to copy the file to.

**Local Applications**

Includes the **Process Name**, **Signer**, **Application Name**, and **Application Group Name** of the application that accessed the file.

**User Interaction**

Includes the **User Response** to the end-user notification, for example **Confirm**.

**Agent details**

Includes the **Agent ID** of the Cortex agent that raised the issue.

**File details in the side panel**

The side panel shows the following details about the file that triggered the issue:

* **Name**
* **Hash**
* **Path**. The full path of the file on the endpoint.
* **Data Volume**
* **Creation Time** and **Modification Time**. When the file was created and last modified, in the endpoint time zone.
* **Original File Type**. The file type that DLP detects from the file content, regardless of the file name extension. Use **Original File Type** to identify files whose extension was changed to hide the real file type. For more information, see True-file type detection.

A field appears only when it has a value. To see **Creation Time**, **Modification Time**, and **Original File Type**, the endpoint must run Cortex agent 9.4 or later.

</details>
