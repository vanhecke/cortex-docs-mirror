# Google GCS

Path: Cortex XSIAM Documentation > Reference and developer docs > Cortex XSIAM XQL > Build XQL queries > Federated Search > Federated Search configuration > Google GCS
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/federated-search/federated-search-configuration/add-a-google-gcs-external-dataset
Products: cortex-xsiam
Summary: Connect a Google Cloud Storage bucket to Federated Search and create an external dataset in Cortex XSIAM.
> **Note:** Federated Search is not enabled by default. To enable it in your tenant, contact your Customer Support Team.

## Prerequisites

* Access to Cortex XSIAM communication. For a list of the authorized IP addresses, see [Enable access to required PANW resources](../../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources.md).
* A GCS bucket that contains your data sources.
* Permissions to modify IAM policies in GCS.

## Steps

1. Configure the connection.
   1. Specify the bucket region. The wizard lists only the regions available for your tenant:
      * If your tenant is on a specific region server, the bucket must be in the same region as your tenant.
      * If your tenant is on a multi-region server, you can select any region in your tenant's multi-region. For example, if your tenant is in the US multi-region, you can select any US region.
   2.  Click Generate to create a new Identity for this connection and copy the generated Identity.

       This is the service account that will allow read access to the GCS bucket.
   3. Grant access to the connection.
      1. In the GCS project, navigate to IAM.
      2. In Allow → View by principals, click Grant access.
      3. Under New principals, paste the Identity you generated in the Federated Search wizard.
      4. Under Assign roles, select the role Storage Object Viewer.
      5. Click Save.
2. Configure the dataset.
   1. In the Federated Search wizard, type a meaningful dataset name and add an optional description. External dataset names must always begin with `external_`.
   2.  In GS URI, specify the partition directory. For example, `gs://bucket-name/table-name/`. Don't use wildcards.

       Your partitioned data must follow the Hive partitioning format, which uses key-value pairs. In your directory, name your partitions in the yyyy-mm-dd format, for example ds=2025-10-07. This creates external datasets based on your partitioned data source paths.

       When you filter a query using the XQL Search time frame selection, the query uses the dates in the partition.
   3. Specify the format. For correct deduction of the schema, you must provide the correct file format. Federated Search supports CSV, Parquet, and JSONL files. For optimal results, we recommend using Parquet format with explicit schema definition. Federated Search supports certain use cases of gzip compressed files. For additional information, please contact your support agent.
3. Test the connection.
4. If the connection was successful, click Next.
5.  Validate the schema.\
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
6. Review all the details. You can go back to change any details you want, save the query and return to the external datasets table, or save and start a query in the XQL query page. Saving and starting a query may take some time.

> **Note:** When you create, delete, or update an external dataset, the action is recorded in the Management Audit Logs under the type External Datasets.
