# Download JSON file of lookup dataset

Path: Cortex XDR Documentation > Configure Cortex XDR > Data management > Dataset management > Lookup datasets > Download JSON file of lookup dataset
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/data-management/dataset-management/lookup-datasets/download-json-file-of-lookup-dataset
Products: cortex-xdr
Summary: Download a lookup dataset as a JSON file.
> **Warning:** ### Prerequisite
>
> **Warning:** Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).
>
> **Warning:** * Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
> * Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

You can only download a JSON file for a lookup dataset, where the **Type** set to **Lookup** on the **Dataset Management** page. This option is not available for any other dataset type.

Additionally, you must have at least **Viewer** access to the lookup dataset to perform a download.

When you download a lookup dataset with field names in a foreign language, the downloaded JSON file displays the fields as `COL_<randomstring>` as opposed to returning the fields in the foreign language as expected.

1. Open the Settings → Configurations → Data Management → Dataset Management page.
2. In the Datasets table, right-click the lookup dataset that you want to download as a JSON file, and select Download.
