# Dataset Management

Path: Cortex XSIAM APIs > Cortex Platform > Dataset Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/dataset-management
Server: https://api-yourfqdn
API version: Cortex XSIAM 3.6
APIs for managing datasets

## Add Dataset

> Add a dataset of type `lookup` with the specified name and schema.> \
>> \
> **Note:** Requests time out after three minutes.> \
>> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/xql/add_dataset":
    post:
      tags:
      - Dataset Management
      summary: Add Dataset
      description: "Add a dataset of type `lookup` with the specified name and schema.\r\n\r\n**Note:** Requests time out after three minutes.\r\n\r\nRequired license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**"
      operationId: post-public_api-v1-xql-add_dataset
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    dataset_name:
                      type: string
                      description: The designated name of the dataset.
                    dataset_type:
                      type: string
                      description: Dataset type. Currently only `lookup` is supported.
                    dataset_schema:
                      type: object
                      description: The schema of the dataset in a comma-separated list of JSON pairs where the key is the field name and the value is the field type.
                      additionalProperties:
                        type: string
                        enum:
                        - text
                        - number
                        - bool
                        - datetime
                  required:
                  - dataset_name
                  - dataset_type
                  - dataset_schema
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  dataset_name:
                    type: string
                    description: Name of the dataset added.
```

## Delete a dataset

> Delete a dataset with the specified name. The following dataset types can be deleted: Lookup, Raw, User, Snapshot, and Correlation. You can only delete a dataset with dependencies by setting `force` to `true`.> \
>> \
> **Note:** The System dataset and other protected datasets cannot be deleted.> \
> - Requests time out after three minutes.> \
>> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v2/xql/delete_dataset":
    post:
      tags:
      - Dataset Management
      summary: Delete a dataset
      description: "Delete a dataset with the specified name. The following dataset types can be deleted: Lookup, Raw, User, Snapshot, and Correlation. You can only delete a dataset with dependencies by setting `force` to `true`.\r\n\r\n**Note:** The System dataset and other protected datasets cannot be deleted.\r\n- Requests time out after three minutes.\r\n\r\nRequired license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**"
      operationId: post-public_api-v1-xql-delete_dataset
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    dataset_name:
                      type: string
                      description: The name of the dataset to be deleted.
                    force:
                      type: boolean
                      description: "**Warning:** Setting this to `true` forces deletion even when there are dependencies."
                  required:
                  - dataset_name
      responses:
        '200':
          description: OK
```

## Get all datasets

> Retrieve a list of all the datasets and their properties.> \
>> \
> **Note:** Requests time out after three minutes.> \
>> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/xql/get_datasets":
    post:
      tags:
      - Dataset Management
      summary: Get all datasets
      description: "Retrieve a list of all the datasets and their properties.\r\n\r\n**Note:** Requests time out after three minutes.\r\n\r\nRequired license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**"
      operationId: post-public_api-v1-xql-get_datasets
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: array
                    items:
                      type: object
                      properties:
                        dataset_name:
                          type: string
                          description: Dataset name.
                        type:
                          type: string
                          description: 'Dataset type. Can be one of the following: `System`, `Lookup`, `Raw`, `User`, `Snapshot`, `Correlation`, `System Audit`.'
                        log_update_type:
                          type: string
                          description: 'Log update type. Can be one of the following: `Logs` (event logs are updated continuously), `State` (the current state is updated periodically).'
                        last_updated:
                          type: integer
                          description: Integer in timestamp epoch milliseconds. When the data in the dataset was last updated.
                        total_days_stored:
                          type: integer
                          description: Number of dats the data is stored in the tenant, which is comprised of `hot_range` + `cold_range`.
                        hot_range:
                          type: object
                          description: The time period of the hot storage from the start date to the end date.
                          properties:
                            from:
                              type: integer
                              description: "    Integer in timestamp epoch milliseconds."
                            to:
                              type: integer
                              description: Integer in timestamp epoch milliseconds.
                        cold_range:
                          type: object
                          description: The time period of the cold storage from the start date to the end date.
                          properties:
                            from:
                              type: integer
                              description: Integer in timestamp epoch milliseconds.
                            to:
                              type: integer
                              description: Integer in timestamp epoch milliseconds.
                        total_size_stored:
                          type: integer
                          description: Actual size of the data (in bytes) that is stored in the tenant. This number is dependent on the events stored in the hot storage. For the xdr_data dataset, where the first 31 days of storage are included with your license, the first 31 days are not included in the `total_size_stored` number.
                        average_daily_size:
                          type: integer
                          description: Average daily amount stored (in bytes) in the tenant. This number is dependent on the events stored in the hot storage.
                        total_events:
                          type: integer
                          description: Number of total events/logs that are stored in the tenant. This number is dependent on the events stored in the hot storage.
                        average_event_size:
                          type: integer
                          description: Average size (in bytes) of a single event in the dataset (`total_size_stored` divided by the `total_events`). This number is dependent on the events stored in the hot storage.
                        ttl:
                          type: integer
                          description: Time to live. Defines when lookup entries expire and are removed automatically from the lookup dataset.
                        default_query_target:
                          type: boolean
                          description: 'whether the dataset is configured to use as your default query target in XQL Search, so when you write your queries you do not need to define a dataset. Can be one of the following: `True`, `False`.'
```
