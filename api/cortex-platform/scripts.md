# Scripts
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/scripts, xdr-api/cortex-platform/scripts, cortex-cloud-api/cortex-platform/scripts, agentix-api/cortex-agentix/scripts

APIs for managing scripts

## Get a script

>  Get a script by filtering based on its name or ID. The script's YAML is returned in a ZIP file.\
> \
>  Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Scripts`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/scripts/get` (post-public_api-v1-scripts-get)
Get a script by filtering based on its name or ID. The script's YAML is returned in a ZIP file. Requires the granular RBAC permission for this feature.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filter` (object): Filter fields.
    - `field` (enum: id, name): Identifies the script field the filter is matching. Filters are based on the following keywords: - `name`: Script name - `id`: Script ID
    - `value` (string): Value that this filter must match.
Responses:
- 200: OK
  - (object)

[/only]

[only AGENTIX]

**POST** `/public_api/v1/scripts/get` (post-public_api-v1-scripts-get)
Get a script by filtering based on its name or ID. The script's YAML is returned in a ZIP file. Requires the granular RBAC permission for this feature.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filter` (object): Filter fields.
    - `field` (string, enum: id, name): Identifies the script field the filter is matching. Filters are based on the following keywords: - `name`: Script name - `id`: Script ID
    - `value` (string): Value that this filter must match.
Responses:
- 200: OK
  - (object)

[/only]

## Insert or update a script

> Update or add a script by passing the YAML in a ZIP file.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Scripts`

**POST** `/public_api/v1/scripts/insert` (post-public_api-v1-scripts-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (multipart/form-data):
- `file` (string binary): The script in YAML in a zipped file.
Responses:
- 200: OK
  - `objects` (object)
    - `failures_items` (array of object): This field in the response indicates that the script IDs listed failed to be added.
      - `error` (string): Error message.
      - `id` (string): Script ID of the script that failed to be added.
  - `objects_count` (integer): The number of scripts identified and attempted to be added.

## Delete a script

> Delete a script by filtering based on its name or ID.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Scripts`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/scripts/delete` (post-public_api-v1-scripts-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filter` (object): Filter fields.
    - `field` (enum: id, name): Identifies the playbook field the filter is matching. Filters are based on the following keywords: - `name`: Playbook name - `id`: Playbook ID
    - `value` (string): Value that this filter must match.
Responses:
- 200: OK
  - `objects` (object)
    - `failures_items` (array of object): This field in the response indicates that the script IDs listed failed to be deleted.
      - `error` (string): Error message.
      - `id` (string): Script ID of the script that failed to be deleted.
    - `succeeded_items` (array of object): This field in the response indicates that the script IDs listed were successfully deleted.
      - `id` (string): Script ID of the script that was successfully deleted.
  - `objects_count` (integer): The number of scripts identified and attempted to be deleted.

[/only]

[only AGENTIX]

**POST** `/public_api/v1/scripts/delete` (post-public_api-v1-scripts-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filter` (object): Filter fields.
    - `field` (string, enum: id, name): Identifies the playbook field the filter is matching. Filters are based on the following keywords: - `name`: Playbook name - `id`: Playbook ID
    - `value` (string): Value that this filter must match.
Responses:
- 200: OK
  - `objects` (object)
    - `failures_items` (array of object): This field in the response indicates that the script IDs listed failed to be deleted.
      - `error` (string): Error message.
      - `id` (string): Script ID of the script that failed to be deleted.
    - `succeeded_items` (array of object): This field in the response indicates that the script IDs listed were successfully deleted.
      - `id` (string): Script ID of the script that was successfully deleted.
  - `objects_count` (integer): The number of scripts identified and attempted to be deleted.

[/only]
