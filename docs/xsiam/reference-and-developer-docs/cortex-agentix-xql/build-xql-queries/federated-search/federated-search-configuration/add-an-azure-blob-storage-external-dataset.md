# Azure Blob Storage

Path: Cortex XSIAM Documentation > Reference and developer docs > Cortex XSIAM XQL > Build XQL queries > Federated Search > Federated Search configuration > Azure Blob Storage
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/federated-search/federated-search-configuration/add-an-azure-blob-storage-external-dataset
Products: cortex-xsiam
Summary: Connect Azure Blob Storage to Federated Search and create an external dataset in Cortex XSIAM.
> **Note:** Federated Search is not enabled by default. To enable it in your tenant, contact your Customer Support Team.

## Prerequisites

* Access to Cortex XSIAM communication. For a list of the authorized IP addresses, see [Enable access to required PANW resources](../../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources.md).
* An Azure Blob Storage blob with your data sources.
* Permissions to modify IAM policies in Azure Blob Storage.

## Steps

1.  Create a new registration in Azure Blob Storage to be used by Federated Search.

    1. In your Azure tenant, navigate to All Services → App registrations, and click New registration.
    2. Fill the following fields as below:
       * Name: Type a name
       * Supported account types: Accounts in this organizational directory only
       * Redirect URI: Leave blank for now.
    3. Click Register.

    > **Note:**
> Copy the Directory (tenant) ID, the Application (client) ID, and the Object ID. You will use these in the connection step.

2. Configure the connection.
   1. In the Federated Search wizard, paste the following values from Azure: Directory ID, Application ID, Object ID.
   2. Specify the blob region. If you configure a blob in a region different from your tenant’s location, the data will be transferred outside the blob’s region. You must ensure this cross-region data transfer complies with your organization’s data residency and compliance requirements.
   3.  Click Generate to create a new Identity for this connection and copy the generated Identity.

       This is the identity used to establish the trust with Azure Storage.
3. Create credentials for the application.
   1. In your Azure tenant, under All services → App registrations, select your application and click Add a certificate or secret.
   2. Select Federated credentials and click Add credential.
   3. In the Add a credential page, fill in the following values:
      * Federated credential scenario: Other issuer
      * Issuer: https://accounts.google.com
      * Type: Explicit subject identifier
      * Value: Identity you generated above in the Federated Search wizard.
   4. Type a name and description, and click Add.
4. Assign a role to the application.
   1. In Azure → Storage accounts, select your blob.
   2. Select the container and, in the left menu, click Access Control (IAM).
   3. Under Check Access, click Add role assignment.
   4. In Role → Job function roles, select Storage Blob Data Reader and click Next.
   5. For the Assign access to field, select User, group, or service principal.
   6. Click Select members, search for the name of your app registration. Select the app registration and click Select.
   7. Click Review + assign to finalize.
5. Configure the dataset.
   1. In the Federated Search wizard, type a meaningful dataset name and add an optional description. External dataset names must always begin with `external_`.
   2.  In Container URL, specify the partition directory. For example, `https://storage-account-name.blob.core.windows.net/container-name/table-name/`. Don't use wildcards.

       Your partitioned data must follow the Hive partitioning format, which uses key-value pairs. Name your partitions in the yyyy-mm-dd format, for example ds=2025-10-07. This creates external datasets based on your partitioned data source paths.

       When you filter a query using the XQL Search time frame selection, the query uses the dates in the partition.
   3. Specify the format. For correct deduction of the schema, you must provide the correct file format. Federated Search supports CSV, Parquet, and JSONL files. For optimal results, we recommend using Parquet format with explicit schema definition. Federated Search supports certain use cases of gzip compressed files. For additional information, please contact your support agent.
6. Test the connection.
7. If the connection was successful, click Next.
8.  Validate the schema.\
    Cortex XSIAM performs an automated schema discovery process by sampling approximately 500 events, typically from the most recent partitions available in the configured path.\
    The auto-discovery relies on sampling and may not capture less common event types or fields that appear infrequently within the dataset. As a result, some fields visible in broader searches may not be included in the initially detected schema. This process also conducts validations to catch as many field type mismatches as possible, though due to the high volume of data involved, it cannot detect all mismatches.\
    \
    The auto-discovery process is meant to accelerate onboarding by generating a baseline schema, however you can still refine the schema as needed.

    > **Note:**
> We highly recommend that you don't change the auto-detected schema. However, if the auto-detected schema is incorrect, you can add, edit or delete fields.

    * Missing fields: For json files and csv files, even if there are missing fields in the detected schema, your query will run successfully. For parquet files, the full schema is always deduced. If there's a partial schema and you add new fields to the actual data, the query will also run correctly.
    * Field type mismatch: If a type mismatch is detected during onboarding, Cortex XSIAM displays an error message with the specific field name and allows you to change the field type. If the type mismatch is found while running a query, the query fails and Cortex XSIAM displays an error message. In this case, you must change the field type accordingly in the Dataset management page under **Settings → Configurations → Data Management → Dataset management → External Datasets**.
    * You can't delete the ds field, which is used for Hive partitioning.
    * After you save the schema, you can't delete any fields you added during setup.
9. Review all the details. You can go back to change any details you want, save the query and return to the external datasets table, or save and start a query in the XQL query page. Saving and starting a query can take some time.

> **Note:** When you create, delete, or update an external dataset, the action is recorded in the Management Audit Logs under the type External Datasets.
