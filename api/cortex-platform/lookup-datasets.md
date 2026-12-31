# Lookup Datasets
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/lookup-datasets, xdr-api/cortex-platform/lookup-datasets, cortex-cloud-api/cortex-platform/lookup-datasets, agentix-api/cortex-agentix/lookup-datasets

APIs for lookup datasets

## Add or update data in a lookup dataset

[only XSIAM]

> Add or update data in a lookup dataset.> \
>> \
> When updating data, any field not specified in the \`data\` field, but specified on at least one of the rows, will be set to \`None\`.> \
>> \
> The \[Add or update data in a lookup dataset]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/lookup-datasets#post-public\_api-v1-xql-lookups-add\_data) endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds.> \
>> \
> \*\*Note: \*\* > \
>> \
> \- The maximum size of a lookup dataset is 50 MB. Attempting to exceed this limit will fail.> \
> \- Requests time out after three minutes.> \
>> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Add or update data in a lookup dataset.> \
>> \
> When updating data, any field not specified in the \`data\` field, but specified on at least one of the rows, will be set to \`None\`.> \
>> \
> The \[Add or update data in a lookup dataset]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/lookup-datasets#post-public\_api-v1-xql-lookups-add\_data) endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds.> \
>> \
> \*\*Note: \*\* > \
>> \
> \- The maximum size of a lookup dataset is 50 MB. Attempting to exceed this limit will fail.> \
> \- Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Add or update data in a lookup dataset.> \
>> \
> When updating data, any field not specified in the \`data\` field, but specified on at least one of the rows, will be set to \`None\`.> \
>> \
> The \`/public\_api/xql/lookups/add\_data/\` endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds.> \
>> \
> \*\*Note: \*\* > \
>> \
> \- The maximum size of a lookup dataset is 50 MB. Attempting to exceed this limit will fail.> \
> \- Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Add or update data in a lookup dataset.> \
>> \
> When updating data, any field not specified in the \`data\` field, but specified on at least one of the rows, will be set to \`None\`.> \
>> \
> The \[Add or update data in a lookup dataset]\(https://app.gitbook.com/s/jP7n9HvCP3W3VmkFvzE2/cortex-agentix/lookup-datasets#post-public\_api-v1-xql-lookups-add\_data)  endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds.> \
>> \
> \*\*Note: \*\* > \
>> \
> \- The maximum size of a lookup dataset is 50 MB. Attemping to exceed this limit will fail.> \
> \- Requests time out after three minutes.> \
>> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Lookup Datasets`

[only XSIAM]

**POST** `/public_api/v1/xql/lookups/add_data` (post-public_api-v1-xql-lookups-add_data)
Add or update data in a lookup dataset. When updating data, any field not specified in the `data` field, but specified on at least one of the rows, will be set to `None`. The [Add or update data in a lookup dataset](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/lookup-datasets#post-public_api-v1-xql-lookups-add_data) endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds. **Note: ** - The maximum size of a lookup dataset is 50 MB. Attempting to exceed this limit will fail. - Requests time out after three minutes. Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `data` (object, required): Key-value pairs of data entries.
    - (any key: string)
  - `dataset_name` (string, required): Unique dataset name
  - `key_fields` (array of string): The fields used to identify existing records. If there is not an exact match to the key_fields specified, a new row is created. When you specify `key_fields`, these fields are mandatory in data entries. When `key_fields` are not specified, existing data entries are not updated, and new entries are added with the specified data.
Responses:
- 200: OK
  - `added` (integer)
  - `skipped` (integer)
  - `updated` (integer)

[/only]

[only XDR]

**POST** `/public_api/v1/xql/lookups/add_data` (post-public_api-v1-xql-lookups-add_data)
Add or update data in a lookup dataset. When updating data, any field not specified in the `data` field, but specified on at least one of the rows, will be set to `None`. The [Add or update data in a lookup dataset](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/lookup-datasets#post-public_api-v1-xql-lookups-add_data) endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds. **Note: ** - The maximum size of a lookup dataset is 50 MB. Attempting to exceed this limit will fail. - Requests time out after three minutes. **Required license:** Cortex XDR.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `data` (object, required): Key-value pairs of data entries.
    - (any key: string)
  - `dataset_name` (string, required): Unique dataset name
  - `key_fields` (array of string): The fields used to identify existing records. If there is not an exact match to the key_fields specified, a new row is created. When you specify `key_fields`, these fields are mandatory in data entries. When `key_fields` are not specified, existing data entries are not updated, and new entries are added with the specified data.
Responses:
- 200: OK
  - `added` (integer)
  - `skipped` (integer)
  - `updated` (integer)

[/only]

[only CLOUD]

**POST** `/public_api/v1/xql/lookups/add_data` (post-public_api-v1-xql-lookups-add_data)
Add or update data in a lookup dataset. When updating data, any field not specified in the `data` field, but specified on at least one of the rows, will be set to `None`. The `/public_api/xql/lookups/add_data/` endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds. **Note: ** - The maximum size of a lookup dataset is 50 MB. Attempting to exceed this limit will fail. - Requests time out after three minutes. **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `data` (object, required): Key-value pairs of data entries.
    - (any key: string)
  - `dataset_name` (string, required): Unique dataset name
  - `key_fields` (array of string): The fields used to identify existing records. If there is not an exact match to the key_fields specified, a new row is created. When you specify `key_fields`, these fields are mandatory in data entries. When `key_fields` are not specified, existing data entries are not updated, and new entries are added with the specified data.
Responses:
- 200: OK
  - `added` (integer)
  - `skipped` (integer)
  - `updated` (integer)

[/only]

[only AGENTIX]

**POST** `/public_api/v1/xql/lookups/add_data` (post-public_api-v1-xql-lookups-add_data)
Add or update data in a lookup dataset. When updating data, any field not specified in the `data` field, but specified on at least one of the rows, will be set to `None`. The [Add or update data in a lookup dataset](https://app.gitbook.com/s/jP7n9HvCP3W3VmkFvzE2/cortex-agentix/lookup-datasets#post-public_api-v1-xql-lookups-add_data) endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds. **Note: ** - The maximum size of a lookup dataset is 50 MB. Attemping to exceed this limit will fail. - Requests time out after three minutes. Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `data` (object, required): Key-value pairs of data entries.
    - (any key: string)
  - `dataset_name` (string, required): Unique dataset name
  - `key_fields` (array of string): The fields used to identify existing records. If there is not an exact match to the key_fields specified, a new row is created. When you specify `key_fields`, these fields are mandatory in data entries. When `key_fields` are not specified, existing data entries are not updated, and new entries are added with the specified data.
Responses:
- 200: OK
  - `added` (integer)
  - `skipped` (integer)
  - `updated` (integer)

[/only]

## Remove data from a lookup dataset

[only XSIAM]

> Remove data from a dataset based on the specified parameters. If any one of the filter sets are not found, the API does not delete any data.> \
>> \
> The \[Remove data from a lookup dataset]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/lookup-datasets#post-public\_api-v1-xql-lookups-remove\_data)  endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds.> \
>> \
> \*\*Note:\*\* > \
> \- All lookup entries matching any of the filter blocks are deleted. To match a filter block, a lookup entry must match all the specified fields as if there were an \`AND\` operator between them. > \
> \- Requests time out after three minutes.> \
>> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Remove data from a dataset based on the specified parameters. If any one of the filter sets are not found, the API does not delete any data.> \
>> \
> The \[Remove data from a lookup dataset]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/lookup-datasets#post-public\_api-v1-xql-lookups-remove\_data)  endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds.> \
>> \
> \*\*Note:\*\* > \
> \- All lookup entries matching any of the filter blocks are deleted. To match a filter block, a lookup entry must match all the specified fields as if there were an \`AND\` operator between them. > \
> \- Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Remove data from a dataset based on the specified parameters. If any one of the filter sets are not found, the API does not delete any data.> \
>> \
> The \`/public\_api/xql/lookups/remove\_data/\`  endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds.> \
>> \
> \*\*Note:\*\* > \
> \- All lookup entries matching any of the filter blocks are deleted. To match a filter block, a lookup entry must match all the specified fields as if there were an \`AND\` operator between them. > \
> \- Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Remove data from a dataset based on the specified parameters. If any one of the filter sets are not found, the API does not delete any data.> \
>> \
> The \[Remove data from a lookup dataset]\(https://app.gitbook.com/s/jP7n9HvCP3W3VmkFvzE2/cortex-agentix/lookup-datasets#post-public\_api-v1-xql-lookups-remove\_data)  endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds.> \
>> \
> \*\*Note:\*\* > \
> \- All lookup entries matching any of the filter blocks are deleted. To match a filter block, a lookup entry must match all the specified fields as if there were an \`AND\` operator between them. > \
> \- Requests time out after three minutes.> \
>> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Lookup Datasets`

[only XSIAM]

**POST** `/public_api/v1/xql/lookups/remove_data` (post-public_api-v1-xql-lookups-remove_data)
Remove data from a dataset based on the specified parameters. If any one of the filter sets are not found, the API does not delete any data. The [Remove data from a lookup dataset](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/lookup-datasets#post-public_api-v1-xql-lookups-remove_data) endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds. **Note:** - All lookup entries matching any of the filter blocks are deleted. To match a filter block, a lookup entry must match all the specified fields as if there were an `AND` operator between them. - Requests time out after three minutes. Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): The name of the dataset to delete.
  - `filters` (object, required): Key-value pairs of fields to query in datasets. A lookup entry must match all the specified fields as if there were an `AND` operator between them. You can use one or more fields, up to the number of fields in the schema.
    - (any key: string)
Responses:
- 200: OK
  - `deleted` (integer): Number of entries deleted successfully.

[/only]

[only XDR]

**POST** `/public_api/v1/xql/lookups/remove_data` (post-public_api-v1-xql-lookups-remove_data)
Remove data from a dataset based on the specified parameters. If any one of the filter sets are not found, the API does not delete any data. The [Remove data from a lookup dataset](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/lookup-datasets#post-public_api-v1-xql-lookups-remove_data) endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds. **Note:** - All lookup entries matching any of the filter blocks are deleted. To match a filter block, a lookup entry must match all the specified fields as if there were an `AND` operator between them. - Requests time out after three minutes. **Required license:** Cortex XDR.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): The name of the dataset to delete.
  - `filters` (object, required): Key-value pairs of fields to query in datasets. A lookup entry must match all the specified fields as if there were an `AND` operator between them. You can use one or more fields, up to the number of fields in the schema.
    - (any key: string)
Responses:
- 200: OK
  - `deleted` (integer): Number of entries deleted successfully.

[/only]

[only CLOUD]

**POST** `/public_api/v1/xql/lookups/remove_data` (post-public_api-v1-xql-lookups-remove_data)
Remove data from a dataset based on the specified parameters. If any one of the filter sets are not found, the API does not delete any data. The `/public_api/xql/lookups/remove_data/` endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds. **Note:** - All lookup entries matching any of the filter blocks are deleted. To match a filter block, a lookup entry must match all the specified fields as if there were an `AND` operator between them. - Requests time out after three minutes. **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): The name of the dataset to delete.
  - `filters` (object, required): Key-value pairs of fields to query in datasets. A lookup entry must match all the specified fields as if there were an `AND` operator between them. You can use one or more fields, up to the number of fields in the schema.
    - (any key: string)
Responses:
- 200: OK
  - `deleted` (integer): Number of entries deleted successfully.

[/only]

[only AGENTIX]

**POST** `/public_api/v1/xql/lookups/remove_data` (post-public_api-v1-xql-lookups-remove_data)
Remove data from a dataset based on the specified parameters. If any one of the filter sets are not found, the API does not delete any data. The [Remove data from a lookup dataset](https://app.gitbook.com/s/jP7n9HvCP3W3VmkFvzE2/cortex-agentix/lookup-datasets#post-public_api-v1-xql-lookups-remove_data) endpoint does not support concurrent edits. Sending concurrent calls to this endpoint can cause data to be unintentionally overwritten or deleted. To allow sufficient time for each API call to complete its operation before initiating another one, assume that 1000 entries can be added per API every 10 seconds. **Note:** - All lookup entries matching any of the filter blocks are deleted. To match a filter block, a lookup entry must match all the specified fields as if there were an `AND` operator between them. - Requests time out after three minutes. Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): The name of the dataset to delete.
  - `filters` (object, required): Key-value pairs of fields to query in datasets. A lookup entry must match all the specified fields as if there were an `AND` operator between them. You can use one or more fields, up to the number of fields in the schema.
    - (any key: string)
Responses:
- 200: OK
  - `deleted` (integer): Number of entries deleted successfully.

[/only]

## Get data from a lookup dataset

[only XSIAM]

> Get data from a lookup dataset according to the specified filter fields. All lookup entries matching any of the filter blocks are returned. To match a filter block, a lookup entry must match all the specified fields as if there were an \`AND\` operator between them. If no filters are specified, return all lookup entries. > \
>> \
> \*\*Note:\*\* > \
>> \
> \- The maximum number of entries returned is 10,000. > \
> \- Requests time out after three minutes.> \
>> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Get data from a lookup dataset according to the specified filter fields. All lookup entries matching any of the filter blocks are returned. To match a filter block, a lookup entry must match all the specified fields as if there were an \`AND\` operator between them. If no filters are specified, return all lookup entries. > \
>> \
> \*\*Note:\*\* > \
>> \
> \- The maximum number of entries returned is 10,000. > \
> \- Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get data from a lookup dataset according to the specified filter fields. All lookup entries matching any of the filter blocks are returned. To match a filter block, a lookup entry must match all the specified fields as if there were an \`AND\` operator between them. If no filters are specified, return all lookup entries. > \
>> \
> \*\*Note:\*\* > \
>> \
> \- The maximum number of entries returned is 10,000. > \
> \- Requests time out after three minutes.> \
>> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Get data from a lookup dataset according to the specified filter fields. All lookup entries matching any of the filter blocks are returned. To match a filter block, a lookup entry must match all the specified fields as if there were an \`AND\` operator between them. If no filters are specified, return all lookup entries. > \
>> \
> \*\*Note:\*\* > \
>> \
> \- The maximum number of entries returned is 10,000. > \
> \- Requests time out after three minutes.> \
>> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Lookup Datasets`

[only XSIAM]

**POST** `/public_api/v1/xql/lookups/get_data` (post-public_api-v1-xql-lookups-get_data)
Get data from a lookup dataset according to the specified filter fields. All lookup entries matching any of the filter blocks are returned. To match a filter block, a lookup entry must match all the specified fields as if there were an `AND` operator between them. If no filters are specified, return all lookup entries. **Note:** - The maximum number of entries returned is 10,000. - Requests time out after three minutes. Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): Name of the dataset to query.
  - `filters` (array of object): Key-value pairs of fields to query in a dataset. A lookup entry must match all the specified fields as if there were an `AND` operator between them. You can use one or more fields, up to the number of fields in the schema.
  - `limit` (integer): The maximum number of results to return. If this is not specified, return all lookup entries that match the filter criteria.
Responses:
- 200: OK
  - `data` (object)
    - (any key: string)
  - `filter_count` (integer): Number of entries that match the filter.
  - `total_count` (integer): Total number of entries.

[/only]

[only XDR]

**POST** `/public_api/v1/xql/lookups/get_data` (post-public_api-v1-xql-lookups-get_data)
Get data from a lookup dataset according to the specified filter fields. All lookup entries matching any of the filter blocks are returned. To match a filter block, a lookup entry must match all the specified fields as if there were an `AND` operator between them. If no filters are specified, return all lookup entries. **Note:** - The maximum number of entries returned is 10,000. - Requests time out after three minutes. **Required license:** Cortex XDR.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): Name of the dataset to query.
  - `filters` (array of object): Key-value pairs of fields to query in a dataset. A lookup entry must match all the specified fields as if there were an `AND` operator between them. You can use one or more fields, up to the number of fields in the schema.
  - `limit` (integer): The maximum number of results to return. If this is not specified, return all lookup entries that match the filter criteria.
Responses:
- 200: OK
  - `data` (object)
    - (any key: string)
  - `filter_count` (integer): Number of entries that match the filter.
  - `total_count` (integer): Total number of entries.

[/only]

[only CLOUD]

**POST** `/public_api/v1/xql/lookups/get_data` (post-public_api-v1-xql-lookups-get_data)
Get data from a lookup dataset according to the specified filter fields. All lookup entries matching any of the filter blocks are returned. To match a filter block, a lookup entry must match all the specified fields as if there were an `AND` operator between them. If no filters are specified, return all lookup entries. **Note:** - The maximum number of entries returned is 10,000. - Requests time out after three minutes. **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): Name of the dataset to query.
  - `filters` (array of object): Key-value pairs of fields to query in a dataset. A lookup entry must match all the specified fields as if there were an `AND` operator between them. You can use one or more fields, up to the number of fields in the schema.
  - `limit` (integer): The maximum number of results to return. If this is not specified, return all lookup entries that match the filter criteria.
Responses:
- 200: OK
  - `data` (object)
    - (any key: string)
  - `filter_count` (integer): Number of entries that match the filter.
  - `total_count` (integer): Total number of entries.

[/only]

[only AGENTIX]

**POST** `/public_api/v1/xql/lookups/get_data` (post-public_api-v1-xql-lookups-get_data)
Get data from a lookup dataset according to the specified filter fields. All lookup entries matching any of the filter blocks are returned. To match a filter block, a lookup entry must match all the specified fields as if there were an `AND` operator between them. If no filters are specified, return all lookup entries. **Note:** - The maximum number of entries returned is 10,000. - Requests time out after three minutes. Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dataset_name` (string, required): Name of the dataset to query.
  - `filters` (array of object): Key-value pairs of fields to query in a dataset. A lookup entry must match all the specified fields as if there were an `AND` operator between them. You can use one or more fields, up to the number of fields in the schema.
  - `limit` (integer): The maximum number of results to return. If this is not specified, return all lookup entries that match the filter criteria.
Responses:
- 200: OK
  - `data` (object)
    - (any key: string)
  - `filter_count` (integer): Number of entries that match the filter.
  - `total_count` (integer): Total number of entries.

[/only]
