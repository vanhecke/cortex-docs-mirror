# XQL User Datasets
Applies to: XSIAM CLOUD
src: xsiam-api/cortex-platform/xql-user-datasets, cortex-cloud-api/cortex-platform/xql-user-datasets

APIs for managing XQL user datasets.

## Define an XQL user dataset

[only XSIAM]

> Define an XQL user dataset based on an existing BigQuery table created by the user.> \
>> \
> \*\*Note:\*\* BigQuery table must be an existing table under public\_access\_user.> \
>> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*> \
>> \
> These APIs are only applicable from within the XSIAM Notebook environment.

[/only]

[only CLOUD]

> Define an XQL user dataset based on an existing BigQuery table created by the user.> \
>> \
> \*\*Note:\*\* BigQuery table must be an existing table under public\_access\_user.> \
>> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.> \
>> \
> These APIs are only applicable from within the XSIAM Notebook environment.

[/only]

Server: `https://api-yourfqdn`

Tag `XQL user datasets`

**POST** `/public_api/v1/dataset/define_dataset` (post-public_api-v1-dataset-define_dataset)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `table_name` (string, required): An existing BigQuery table name that was created by the user.
Responses:
- 200: OK

## Get created XQL user datasets

[only XSIAM]

> Retrieve a list of all XQL user datasets created using the Cortex SDK.> \
>> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*> \
>> \
> These APIs are only applicable from within the XSIAM Notebook environment.

[/only]

[only CLOUD]

> Retrieve a list of all XQL user datasets created using the Cortex SDK.> \
>> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.> \
>> \
> These APIs are only applicable from within the XSIAM Notebook environment.

[/only]

Server: `https://api-yourfqdn`

Tag `XQL user datasets`

**POST** `/public_api/v1/dataset/get_created_datasets` (post-public_api-v1-dataset-get_created_datasets)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- (object)
Responses:
- 200: OK
  - `datasets` (array of string): A list of created datasets.

## Delete an XQL user dataset

[only XSIAM]

> Delete an XQL user dataset that was created by the Cortex SDK.> \
>> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*> \
>> \
> These APIs are only applicable from within the XSIAM Notebook environment.

[/only]

[only CLOUD]

> Delete an XQL user dataset that was created by the Cortex SDK.> \
>> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.> \
>> \
> These APIs are only applicable from within the XSIAM Notebook environment.

[/only]

Server: `https://api-yourfqdn`

Tag `XQL user datasets`

**POST** `/public_api/v1/dataset/delete_dataset` (post-public_api-v1-dataset-delete_dataset)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): The dataset name to be deleted.
  - `delete_underlying_bq_table` (boolean, default `false`): Define whether or not to delete the BigQuery table related to the dataset.
Responses:
- 200: OK
  - (object)
