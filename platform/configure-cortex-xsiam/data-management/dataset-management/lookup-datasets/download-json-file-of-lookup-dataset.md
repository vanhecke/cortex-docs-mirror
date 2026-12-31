# Download JSON file of lookup dataset
> Download a lookup dataset as JSON from Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: data-retention
src: cortex-xsiam/configure-cortex-xsiam/data-management/dataset-management/lookup-datasets/download-json-file-of-lookup-dataset, cortex-xdr/configure-cortex-xdr/data-management/dataset-management/lookup-datasets/download-json-file-of-lookup-dataset, cortex-cloud-posture-management/data-management/dataset-management/lookup-datasets/download-json-file-of-lookup-dataset, cortex-cloud-runtime-security/data-management/dataset-management/lookup-datasets/download-json-file-of-lookup-dataset, data-security-documentation/data-management/dataset-management/lookup-datasets/download-json-file-of-lookup-dataset, cortex-agentix/configure-cortex-agentix/data-management/dataset-management/lookup-datasets/download-json-file-of-lookup-dataset

**Warning:**
### Prerequisite

Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

* Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
* Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

[/only]

[only AGENTIX]

* Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.

[/only]

You can only download a JSON file for a lookup dataset, where the **Type** set to **Lookup** on the **Dataset Management** page. This option is not available for any other dataset type.

Additionally, you must have at least **Viewer** access to the lookup dataset to perform a download.

When you download a lookup dataset with field names in a foreign language, the downloaded JSON file displays the fields as `COL_<randomstring>` as opposed to returning the fields in the foreign language as expected.

1. Open the **Settings** → **Configurations** → **Data Management** → **Dataset Management** page.
2. In the **Datasets** table, right-click the lookup dataset that you want to download as a JSON file, and select **Download**.
