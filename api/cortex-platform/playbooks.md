# Playbooks
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/playbooks, xdr-api/cortex-platform/playbooks, cortex-cloud-api/cortex-platform/playbooks, agentix-api/cortex-agentix/playbooks

APIs for managing playbooks

## Get a playbook

>  Get a playbook by filtering based on its name or ID. The playbook's YAML is returned in a ZIP file.\
> \
>  Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Playbooks`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/playbooks/get` (post-public_api-v1-playbooks-get)
Get a playbook by filtering based on its name or ID. The playbook's YAML is returned in a ZIP file. Requires the granular RBAC permission for this feature.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filter` (object): Filter fields.
    - `field` (enum: id, name): Identifies the playbook field the filter is matching. Filters are based on the following keywords: - `name`: Playbook name - `id`: Playbook ID
    - `value` (string): Value that this filter must match.
Responses:
- 200: OK

[/only]

[only AGENTIX]

**POST** `/public_api/v1/playbooks/get` (post-public_api-v1-playbooks-get)
Get a playbook by filtering based on its name or ID. The playbook's YAML is returned in a ZIP file. Requires the granular RBAC permission for this feature.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filter` (object): Filter fields.
    - `field` (string, enum: id, name): Identifies the playbook field the filter is matching. Filters are based on the following keywords: - `name`: Playbook name - `id`: Playbook ID
    - `value` (string): Value that this filter must match.
Responses:
- 200: OK

[/only]

## Insert or update playbooks

> Add or update a playbook by passing the YAML in a ZIP file.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Playbooks`

**POST** `/public_api/v1/playbooks/insert` (post-public_api-v1-playbooks-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (multipart/form-data):
- `file` (string binary)
Responses:
- 200: OK
  - `objects` (object)
    - `failures_items` (array of object): This field in the response indicates that the playbook IDs listed failed to be added.
      - `error` (string): Error message.
      - `id` (string): Playbook ID of the playbook that failed to be added.
  - `objects_count` (integer): The number of playbooks identified and attempted to be added.

## Delete a playbook

> Delete a playbook by filtering based on its name or ID.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Playbooks`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/playbooks/delete` (post-public_api-v1-playbooks-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filter` (object): Filter fields.
    - `field` (enum: id, name): Identifies the playbook field the filter is matching. Filters are based on the following keywords: - `name`: Playbook name - `id`: Playbook ID
    - `value` (string): Value that this filter must match.
Responses:
- 200: OK
  - `objects` (object)
    - `failures_items` (array of object): This field in the response indicates that the playbook IDs listed failed to be deleted.
      - `error` (string): Error message.
      - `id` (string): Playbook ID of the playbook that failed to be deleted.
    - `succeeded_items` (array of object): This field in the response indicates that the playbook IDs listed were successfully deleted.
      - `id` (string): Playbook ID of the playbook that was successfully deleted.
  - `objects_count` (integer): The number of playbooks identified and attempted to be deleted.

[/only]

[only AGENTIX]

**POST** `/public_api/v1/playbooks/delete` (post-public_api-v1-playbooks-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filter` (object): Filter fields.
    - `field` (string, enum: id, name): Identifies the playbook field the filter is matching. Filters are based on the following keywords: - `name`: Playbook name - `id`: Playbook ID
    - `value` (string): Value that this filter must match.
Responses:
- 200: OK
  - `objects` (object)
    - `failures_items` (array of object): This field in the response indicates that the playbook IDs listed failed to be deleted.
      - `error` (string): Error message.
      - `id` (string): Playbook ID of the playbook that failed to be deleted.
    - `succeeded_items` (array of object): This field in the response indicates that the playbook IDs listed were successfully deleted.
      - `id` (string): Playbook ID of the playbook that was successfully deleted.
  - `objects_count` (integer): The number of playbooks identified and attempted to be deleted.

[/only]
