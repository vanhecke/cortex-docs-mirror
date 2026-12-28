---
description: Import a lookup dataset into Cortex Cloud Posture Management.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Import a lookup dataset

You can import data from CSV, TSV, or JSON files into Cortex Cloud to create or update lookup datasets. By default, newly created lookup datasets are **Restricted**.

{% hint style="warning" %}
Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).

* Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
* Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.
{% endhint %}

Here's an example of a JSON file in the correct format for upload:

{% code overflow="wrap" %}
```json
{"firstName": "NAME_1", "SurName": "NAME_11", "employeeID": {"id": "ID_AAAAA_2"}}
{"firstName": "NAME_2", "SurName": "NAME_22", "employeeID": {"id": "ID_AAAAA_3"}}
{"firstName": "NAME_3", "SurName": "NAME_32", "employeeID": {"id": "ID_AAAAA_4"}}
```
{% endcode %}

{% hint style="info" %}
When uploading a CSV, TSV, or JSON file, ensure that the file meets the following requirements:

* You can import up to 30 MB of data into a lookup dataset from the **Dataset Management** page. The limit is 50 MB when using Cortex Query Language (XQL) or APIs.
* Field names can contain characters from different languages, special characters, numbers (`0-9`), and underscores (`_`).
* Field names can't exceed 128 characters.
* Field names can't contain duplicate names, white spaces, or carriage returns.
* The file doesn't contain a byte array (binary data) as it can't be uploaded.
* Each line in the JSON file must represent one JSON object. Ensure that no brackets enclose the objects at the top level.
{% endhint %}

1. Select **Settings** → **Configurations** → **Data Management** → **Dataset Management**.
2. Click **Lookup**.
3. Browse to your CSV, TSV, or JSON file. You can only upload a TSV file if it contains a `.tsv` file extension.
4.  (Optional) Under **Name**, type a new name for the target dataset.

    By default, Cortex Cloud uses the name of the original file as the dataset name. You can change it to something more meaningful when users query the dataset. For example, if the original file name is mrkdptusrsnov23.json, you can save the dataset as marketing\_dept\_users\_Nov\_2023.

    Dataset names can include uppercase letters. Queries treat all dataset names as lowercase.

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><p>The name of a dataset created from a TSV file must always include the extension. For example, if the original file name is <code>mrkdptusrsnov23.tsv</code>, you can save the dataset with the name <code>marketing_dept_users_Nov_2023.tsv</code>.</p></div>
5. **Replace the existing data in the dataset** overwrites the data in an existing lookup dataset with the contents of the new file.
6. Click **Add** to add the file as a lookup.\
   The user who performs the import becomes the **Owner** of the object. The dataset is assigned an initial access state (**Restricted** or **Public**) based on your tenant-level access settings.
7.  After receiving a notification reporting that the upload succeeded, **Refresh** <img src="https://1107972533-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FHpcayc1yGiwVhvGJ7DK1%2Fuploads%2Fgit-blob-c3392fdef566b75ef9b2dfde07bfba8a49b63680%2F7a4eb5211231592aa33941e052b5e97bff6cd77ea80ceb63c7851a247327884e.png?alt=media" alt="refresh.png" data-size="line"> to view it in your list of datasets.

    If the upload fails for any reason, you'll receive a notification in the Notification Center.
