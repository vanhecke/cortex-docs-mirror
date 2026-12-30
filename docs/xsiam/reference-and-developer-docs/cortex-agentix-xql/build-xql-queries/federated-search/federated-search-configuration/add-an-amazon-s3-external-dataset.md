# Amazon S3

Path: Cortex XSIAM Documentation > Reference and developer docs > Cortex XSIAM XQL > Build XQL queries > Federated Search > Federated Search configuration > Amazon S3
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/federated-search/federated-search-configuration/add-an-amazon-s3-external-dataset
Products: cortex-xsiam
Summary: Connect an Amazon S3 bucket to Federated Search and create an external dataset in Cortex XSIAM.
> **Note:** Federated Search is not enabled by default. To enable it in your tenant, contact your Customer Support Team.

Before you begin, make sure you have the following:

* Access to Cortex XSIAM communication. For a list of the authorized IP addresses, see [Enable access to required PANW resources](../../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources.md).
* An AWS bucket that contains your data sources.
* Permissions to modify IAM policies in AWS.

## Add an external dataset

1.  In Amazon S3, create an IAM policy to allow access to your bucket.

    1. Navigate to IAM (Access Management) → Policies → Create Policy and select S3.
    2. In Actions Allowed, select Effect → Allow.
    3. In List, select ListBucket.
    4. In Read, select GetObject.
    5. In Resources, click ARN and add your bucket name for both Bucket and Object. For Object, use an asterisk (\*) and select Any object name.
    6. Check the details and click Next.
    7. Click Create Policy.

    Your policy appears in the Policies table.
2. Create a role for the policy you created.
   1. Navigate to IAM → Roles → Create Role.
   2. In the Trusted entity type page, select Web identity.
   3.  In the Web identity page, under Identity provider, select Google, and under Audience, type 00000, and click Next.

       This will later be replaced by the identity created by Cortex XSIAM.
   4. Select your policy and click Next.
   5. Type a name for your role and select Create Role.
3. Configure the connection.
   1. In the Federated Search wizard, type the Role ARN from AWS.
   2. Specify the bucket region. If you configure a bucket in a region different from your tenant’s location, the data will be transferred outside the bucket’s region. You must ensure this cross-region data transfer complies with your organization’s data residency and compliance requirements.
   3.  Click Generate to create a new Identity for this connection and copy the generated Identity.

       This is the identity provided by Cortex XSIAM to create a trust relationship with AWS.
   4. In the AWS IAM console, add a trust relationship by adding the identity you generated above to the role and set a maximum session duration.
      1. In AWS IAM, select Roles.
      2. Select the role you created.
      3.  Click Edit and set Maximum session duration to 12 hours.

          This configures the length of time the session lasts before requiring re-authentication.
      4. Click Save changes.
      5. Select Trust Relationships and click Edit policy.
      6. Replace the value of `accounts.google.com:aud` with the identity you generated above. You can also replace the policy content with the provided code snippet.
      7. Click Update policy.
4. Configure the dataset.
   1. In the Federated Search wizard, type a meaningful dataset name and add an optional description. External dataset names must always begin with `external_`.
   2.  In S3 URI, enter the Amazon S3 path of the partition directory using the S3 format. To find the path, in the AWS bucket click the directory to display Object overview and copy the S3 URI. The path can only include letters, digits, and the symbols "-","_","=",".". For example, `s3://bucket-name/table-name/`. Don't use wildcards.

       Your partitioned data must follow the Hive partitioning format, which uses key-value pairs. In your directory, name your partitions in the yyyy-mm-dd format, for example ds=2025-10-07. This creates external datasets based on your partitioned data source paths.

       When you filter a query using the XQL Search time frame selection, the query uses the dates in the partition.
   3. Specify the format. For correct deduction of the schema, you must provide the correct file format. Federated Search supports CSV, Parquet, and JSONL files. For optimal results, we recommend using Parquet format with explicit schema definition. Federated Search supports certain use cases of gzip compressed files. For additional information, please contact your support agent.
5. Test the connection.
6. If the connection was successful, click Next.
7.  Validate the schema.\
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

8. Review all the details. You can go back to change any details you want, save the query and return to the external datasets table, or save and start a query in the XQL query page. Saving and starting a query can take some time.

> **Note:** When you create, delete, or update an external dataset, the action is recorded in the Management Audit Logs under the type External Datasets.
