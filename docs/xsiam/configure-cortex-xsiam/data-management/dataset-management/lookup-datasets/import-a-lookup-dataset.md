# Import a lookup dataset

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Data management > Dataset management > Lookup datasets > Import a lookup dataset
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/dataset-management/lookup-datasets/import-a-lookup-dataset
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/data-management/dataset-management/lookup-datasets/import-a-lookup-dataset
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/data-management/dataset-management/lookup-datasets/import-a-lookup-dataset
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/data-management/dataset-management/lookup-datasets/import-a-lookup-dataset
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/data-management/dataset-management/lookup-datasets/import-a-lookup-dataset
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/data-management/dataset-management/lookup-datasets/import-a-lookup-dataset
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security, Cortex AgentiX
Products: cortex-xsiam, data-retention
Summary: Import a lookup dataset into Cortex XSIAM.

You can import data from CSV, TSV, or JSON files into Cortex XSIAM to create or update lookup datasets. By default, newly created lookup datasets are **Restricted**.

> **Warning:** Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).
>
> **Warning:** * Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
> * Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

Here's an example of a JSON file in the correct format for upload:

```json
{"firstName": "NAME_1", "SurName": "NAME_11", "employeeID": {"id": "ID_AAAAA_2"}}
{"firstName": "NAME_2", "SurName": "NAME_22", "employeeID": {"id": "ID_AAAAA_3"}}
{"firstName": "NAME_3", "SurName": "NAME_32", "employeeID": {"id": "ID_AAAAA_4"}}
```

> **Note:** When uploading a CSV, TSV, or JSON file, ensure that the file meets the following requirements:
>
> **Note:** * You can import up to 30 MB of data into a lookup dataset from the **Dataset Management** page. The limit is 50 MB when using Cortex Query Language (XQL) or APIs.
> * Field names can contain characters from different languages, special characters, numbers (`0-9`), and underscores (`_`).
> **Note:** * Field names can't exceed 128 characters.
> * Field names can't contain duplicate names, white spaces, or carriage returns.
> **Note:** * The file doesn't contain a byte array (binary data) as it can't be uploaded.
> * Each line in the JSON file must represent one JSON object. Ensure that no brackets enclose the objects at the top level.

1. Select **Settings** → **Configurations** → **Data Management** → **Dataset Management**.
2. Click **Lookup**.
3. Browse to your CSV, TSV, or JSON file. You can only upload a TSV file if it contains a `.tsv` file extension.
4.  (Optional) Under **Name**, type a new name for the target dataset.

    By default, Cortex XSIAM uses the name of the original file as the dataset name. You can change it to something more meaningful when users query the dataset. For example, if the original file name is mrkdptusrsnov23.json, you can save the dataset as marketing_dept_users_Nov_2023.

    Dataset names can include uppercase letters. Queries treat all dataset names as lowercase.

    > **Warning:**
> The name of a dataset created from a TSV file must always include the extension. For example, if the original file name is `mrkdptusrsnov23.tsv`, you can save the dataset with the name `marketing_dept_users_Nov_2023.tsv`.

5. **Replace the existing data in the dataset** overwrites the data in an existing lookup dataset with the contents of the new file.
6. Click **Add** to add the file as a lookup.\
   The user who performs the import becomes the **Owner** of the object. The dataset is assigned an initial access state (**Restricted** or **Public**) based on your tenant-level access settings.
7.  After receiving a notification reporting that the upload succeeded, **Refresh** [image: refresh.png] to view it in your list of datasets.

    If the upload fails for any reason, you'll receive a notification in the Notification Center.
