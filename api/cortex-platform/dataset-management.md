# Dataset Management
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/dataset-management, xdr-api/cortex-platform/dataset-management, cortex-cloud-api/cortex-platform/dataset-management, agentix-api/cortex-agentix/dataset-management

APIs for managing datasets

## Add Dataset

[only XSIAM]

> Add a dataset of type \`lookup\` with the specified name and schema.> \
>> \
> \*\*Note:\*\* Requests time out after three minutes.> \
>> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Add a dataset of type \`lookup\` with the specified name and schema.> \
>> \
> \*\*Note:\*\* Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Add a dataset of type \`lookup\` with the specified name and schema.> \
>> \
> \*\*Note:\*\* Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Add a dataset of type \`lookup\` with the specified name and schema.> \
>> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Dataset Management`

**POST** `/public_api/v1/xql/add_dataset` (post-public_api-v1-xql-add_dataset)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): The designated name of the dataset.
  - `dataset_schema` (object, required): The schema of the dataset in a comma-separated list of JSON pairs where the key is the field name and the value is the field type.
    - (any key: string, enum: text, number, bool, datetime)
  - `dataset_type` (string, required): Dataset type. Currently only `lookup` is supported.
Responses:
- 200: OK
  - `dataset_name` (string): Name of the dataset added.

## Delete a dataset

[only XSIAM]

> Delete a dataset with the specified name. The following dataset types can be deleted: Lookup, Raw, User, Snapshot, and Correlation. You can only delete a dataset with dependencies by setting \`force\` to \`true\`.> \
>> \
> \*\*Note:\*\* The System dataset and other protected datasets cannot be deleted.> \
> \- Requests time out after three minutes.> \
>> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Delete a dataset with the specified name. The following dataset types can be deleted: Lookup, Raw, User, Snapshot, and Correlation. You can only delete a dataset with dependencies by setting \`force\` to \`true\`.> \
>> \
> \*\*Note:\*\* > \
>> \
> -The System dataset and other protected datasets cannot be deleted. > \
> \- Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Delete a dataset with the specified name. The following dataset types can be deleted: Lookup, Raw, User, Snapshot, and Correlation. You can only delete a dataset with dependencies by setting \`force\` to \`true\`.> \
>> \
> \*\*Note:\*\* The System dataset and other protected datasets cannot be deleted.> \
> \- Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Delete a dataset with the specified name. The following dataset types can be deleted: Lookup, Raw, User, Snapshot, and Correlation. You can only delete a dataset with dependencies by setting \`force\` to \`true\`.> \
>> \
> \*\*Note:\*\* The System dataset and other protected datasets cannot be deleted.> \
>> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Dataset Management`

[only XSIAM CLOUD AGENTIX]

**POST** `/public_api/v2/xql/delete_dataset` (post-public_api-v1-xql-delete_dataset)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): The name of the dataset to be deleted.
  - `force` (boolean): **Warning:** Setting this to `true` forces deletion even when there are dependencies.
Responses:
- 200: OK

[/only]

[only XDR]

**POST** `/public_api/v2/xql/delete_dataset` (post-public_api-v1-xql-delete_dataset)
Delete a dataset with the specified name. The following dataset types can be deleted: Lookup, Raw, User, Snapshot, and Correlation. You can only delete a dataset with dependencies by setting `force` to `true`. **Note:** -The System dataset and other protected datasets cannot be deleted. - Requests time out after three minutes. **Required license:** Cortex XDR.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): The name of the dataset to be deleted.
  - `force` (boolean): **Warning:** Setting this to `true` forces deletion even when there are dependencies.
Responses:
- 200: OK

[/only]

## Get all datasets

[only XSIAM]

> Retrieve a list of all the datasets and their properties.> \
>> \
> \*\*Note:\*\* Requests time out after three minutes.> \
>> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Retrieve a list of all the datasets and their properties.> \
>> \
> \*\*Note:\*\* Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Retrieve a list of all the datasets and their properties.> \
>> \
> \*\*Note:\*\* Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Retrieve a list of all the datasets and their properties.> \
>> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Dataset Management`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/xql/get_datasets` (post-public_api-v1-xql-get_datasets)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
Responses:
- 200: OK
  - `reply` (array of object)
    - `average_daily_size` (integer): Average daily amount stored (in bytes) in the tenant. This number is dependent on the events stored in the hot storage.
    - `average_event_size` (integer): Average size (in bytes) of a single event in the dataset (`total_size_stored` divided by the `total_events`). This number is dependent on the events stored in the hot storage.
    - `cold_range` (object): The time period of the cold storage from the start date to the end date.
      - `from` (integer): Integer in timestamp epoch milliseconds.
      - `to` (integer): Integer in timestamp epoch milliseconds.
    - `dataset_name` (string): Dataset name.
    - `default_query_target` (boolean): whether the dataset is configured to use as your default query target in XQL Search, so when you write your queries you do not need to define a dataset. Can be one of the following: `True`, `False`.
    - `hot_range` (object): The time period of the hot storage from the start date to the end date.
      - `from` (integer): Integer in timestamp epoch milliseconds.
      - `to` (integer): Integer in timestamp epoch milliseconds.
    - `last_updated` (integer): Integer in timestamp epoch milliseconds. When the data in the dataset was last updated.
    - `log_update_type` (string): Log update type. Can be one of the following: `Logs` (event logs are updated continuously), `State` (the current state is updated periodically).
    - `total_days_stored` (integer): Number of dats the data is stored in the tenant, which is comprised of `hot_range` + `cold_range`.
    - `total_events` (integer): Number of total events/logs that are stored in the tenant. This number is dependent on the events stored in the hot storage.
    - `total_size_stored` (integer): Actual size of the data (in bytes) that is stored in the tenant. This number is dependent on the events stored in the hot storage. For the xdr_data dataset, where the first 31 days of storage are included with your license, the first 31 days are not included in the `total_size_stored` number.
    - `ttl` (integer): Time to live. Defines when lookup entries expire and are removed automatically from the lookup dataset.
    - `type` (string): Dataset type. Can be one of the following: `System`, `Lookup`, `Raw`, `User`, `Snapshot`, `Correlation`, `System Audit`.

[/only]

[only AGENTIX]

**POST** `/public_api/v1/xql/get_datasets` (post-public_api-v1-xql-get_datasets)
Request body (application/json):
- `request_data` (object)
Responses:
- 200: OK
  - `reply` (array of object)
    - `average_daily_size` (integer): Average daily amount stored (in bytes) in the tenant. This number is dependent on the events stored in the hot storage.
    - `average_event_size` (integer): Average size (in bytes) of a single event in the dataset (`total_size_stored` divided by the `total_events`). This number is dependent on the events stored in the hot storage.
    - `cold_range` (object): The time period of the cold storage from the start date to the end date.
      - `from` (integer): Integer in timestamp epoch milliseconds.
      - `to` (integer): Integer in timestamp epoch milliseconds.
    - `dataset_name` (string): Dataset name.
    - `default_query_target` (boolean): whether the dataset is configured to use as your default query target in XQL Search, so when you write your queries you do not need to define a dataset. Can be one of the following: `True`, `False`.
    - `hot_range` (object): The time period of the hot storage from the start date to the end date.
      - `from` (integer): Integer in timestamp epoch milliseconds.
      - `to` (integer): Integer in timestamp epoch milliseconds.
    - `last_updated` (integer): Integer in timestamp epoch milliseconds. When the data in the dataset was last updated.
    - `log_update_type` (string): Log update type. Can be one of the following: `Logs` (event logs are updated continuously), `State` (the current state is updated periodically).
    - `total_days_stored` (integer): Number of dats the data is stored in the tenant, which is comprised of `hot_range` + `cold_range`.
    - `total_events` (integer): Number of total events/logs that are stored in the tenant. This number is dependent on the events stored in the hot storage.
    - `total_size_stored` (integer): Actual size of the data (in bytes) that is stored in the tenant. This number is dependent on the events stored in the hot storage. For the xdr_data dataset, where the first 31 days of storage are included with your license, the first 31 days are not included in the `total_size_stored` number.
    - `ttl` (integer): Time to live. Defines when lookup entries expire and are removed automatically from the lookup dataset.
    - `type` (string): Dataset type. Can be one of the following: `System`, `Lookup`, `Raw`, `User`, `Snapshot`, `Correlation`, `System Audit`.

[/only]
