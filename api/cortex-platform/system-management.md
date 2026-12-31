# System Management
Applies to: XSIAM
Other versions: AGENTIX `../cortex-agentix/system-management.md`; CLOUD `system-management~cloud.md`; XDR `system-management~xdr.md`
src: xsiam-api/cortex-platform/system-management

APIs for system management

## System Health Check

> Perform a health check of your Cortex environment.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `System management`

**GET** `/public_api/v1/healthcheck` (getHealthcheck)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: OK
  - `status` (string): The condition of your Cortex environment.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get Tenant Info

> Get your tenant license information.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `System management`

**POST** `/public_api/v1/system/get_tenant_info` (post-public_api-v1-system-get_tenant_info)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
Responses:
- 200: OK
  - `reply` (object): List of available licenses, number of devices, and purchased add-ons on your tenant.
    - `attack_surface_management_expiration` (integer)
    - `compute_unit_expiration` (integer)
    - `data_enabled_pro_cloud` (integer)
    - `data_enabled_pro_per_endpoint` (integer)
    - `enabled_forensics` (integer)
    - `enabled_host_insights` (integer)
    - `forensics_expiration` (integer)
    - `host_insights_expiration` (integer)
    - `identity_threat_expiration` (integer)
    - `installed_prevent` (integer)
    - `installed_pro_cloud` (integer)
    - `installed_pro_gb` (integer)
    - `prevent_expiration` (integer)
    - `pro_cloud_expiration` (integer)
    - `pro_gb_expiration` (integer)
    - `pro_per_endpoint_expiration` (integer)
    - `purchased_attack_surface_management` (integer)
    - `purchased_compute_unit` (integer)
    - `purchased_host_insights` (integer)
    - `purchased_prevent` (integer)
    - `purchased_pro_cloud` (object)
      - `agents` (integer)
    - `purchased_pro_gb` (object)
      - `gb` (integer)
    - `purchased_pro_per_endpoint` (object)
      - `agents` (integer)
    - `purchased_threat_intelligence_management` (integer)
    - `purchased_xsiam_ep_cold` (integer)
    - `purchased_xsiam_ep_hot` (integer)
    - `purchased_xsiam_gb_cold` (integer)
    - `purchased_xsiam_gb_hot` (integer)
    - `purchased_xsiam_premium` (object)
      - `agents` (integer)
      - `gb` (integer)
      - `users` (integer)
    - `purchased_xth` (integer)
    - `threat_intelligence_management_expiration` (integer)
    - `xsiam_ep_cold_expiration` (string)
    - `xsiam_ep_hot_expiration` (string)
    - `xsiam_gb_cold_expiration` (string)
    - `xsiam_gb_hot_expiration` (string)
    - `xsiam_premium_expiration` (integer)
    - `xth_expiration` (integer)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal Server Error
  - `reply`

[shared B0008]

## Get Users

> Retrieve a list of the current users in your environment.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `System management`

**POST** `/public_api/v1/rbac/get_users` (post-public_api-v1-rbac-get_users)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object): Request data wrapper
Responses:
- 200: OK
  - `reply` (array of object): JSON object containing the query result.
    - `groups` (array of object): Name of user groups associated with the user, if applicable.
    - `last_logged_in` (integer): Timestamp of when the user last logged in.
    - `role_name` (string): Role name associated with the user.
    - `scope` (array of object): Name of scope associated with the user, if applicable.
    - `user_email` (string): Email address of the user.
    - `user_first_name` (string): First name of the user.
    - `user_last_name` (string): Last name of the user.
    - `user_type` (string): Type of user.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get Roles

> Retrieve information about one or more roles created in your environment.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `System management`

**POST** `/public_api/v1/rbac/get_roles` (post-public_api-v1-rbac-get_roles)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object): A dictionary containing the API request fields.
  - `role_names` (array of string): List of one or more role names in your environment for which you want detailed information.
Responses:
- 200: OK
  - `reply` (array of object): JSON object containing the query result.
    - `created_by` (string): Email of the user who created the Role.
    - `description` (string): Description of the Role, if available.
    - `groups` (array of string): Group names associated with the Role.
    - `insert_time` (integer): Timestamp of when the Role was created.
    - `permissions` (array of string): List of permissions associated with this role.
    - `pretty_name` (string): Name of the role as it appears in the Management Console.
    - `update_time` (integer): Timestamp of when the Role was last updated.
    - `users` (array of string): Email addresses of users associated with the Role.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get User Groups

> Retrieve a list of the current user emails associated with one or more user groups in your environment.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `System management`

**POST** `/public_api/v1/rbac/get_user_group` (post-public_api-v1-rbac-get_user_group)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `group_names` (array of string): List of one or more user group names for which you want the associated users.
Responses:
- 200: OK
  - `reply` (array of object): JSON object containing the query result.
    - `description` (string): Description of the User Group, if available.
    - `group_name` (string): Name of the User Group.
    - `insert_time` (integer): Timestamp of when the User Group was created.
    - `pretty_name` (string): Name of the User Group as it appears in the Management Console.
    - `source` (string): Type of User Group.
    - `update_time` (integer): Timestamp of when the User Group was last updated.
    - `user_email` (array of string): List of email addresses belonging to the users associated with the User Group.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.

[shared B0008]

## Set a User Role

> Add or remove one or more users from a role.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `System management`

**POST** `/public_api/v1/rbac/set_user_role` (post-public_api-v1-rbac-set_user_role)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object): A dictionary containing the API request fields.
  - `role_name` (string): Name of the role you want to add a user to. Send an empty field to remove the user.
  - `user_emails` (array of string): List of one or more user emails of users you want to add to or remove from a role.
Responses:
- 200: OK
  - `reply` (object): JSON object containing the query result.
    - `update_count` (string): Number of updated users.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal Server Error
  - `reply`

[shared B0008]

## Get Risk Score

> Retrieve the risk score of a specific user or endpoint in your environment, along with the reason for the score.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Threat Intel Management add-on.

Server: `https://api-yourfqdn`

Tag `System management`

**POST** `/public_api/v1/get_risk_score` (post-public_api-v1-get_risk_score)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `id` (string, required): Unique ID of a specific user or endpoint. - User ID should be in the following format: `netBIOS/samAccount` - Endpoint ID is the Cortex Agent ID. You can only request one ID at a time.
Responses:
- 200: OK
  - `reply` (object): JSON object containing the query result.
    - `email` (string): Email address.
    - `id` (string): Identification value of the type field.
    - `norm_risk_score` (integer, minimum 0, maximum 1000): Normalization of the risk score.
    - `reasons` (array of object): Details describing when and which case name affected the score.
      - `date created` (string)
      - `description` (string)
      - `points` (integer)
      - `severity` (string)
      - `status` (string)
    - `risk_level` (string, enum: LOW, MED, HIGH): The risk level.
    - `score` (integer): The score assigned to the type.
    - `type` (string): Form of identification element.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get Risky Users

> Retrieve a list of users with the highest risk score in your environment along with the reason affecting each score.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Threat Intel Management add-on.

Server: `https://api-yourfqdn`

Tag `System management`

**POST** `/public_api/v1/get_risky_users` (post-public_api-v1-get_risky_users)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- (object)
Responses:
- 200: OK
  - `reply` (array of object): JSON object containing the query result.
    - `email` (string): Email address.
    - `id` (string): Identification value of the type field.
    - `norm_risk_score` (integer, minimum 0, maximum 1000): Normalization of the risk score.
    - `reasons` (array of object): Details describing when and which case name affected the user score.
      - `date created` (string)
      - `description` (string)
      - `points` (integer)
      - `severity` (string)
      - `status` (string)
    - `risk_level` (string, enum: LOW, MED, HIGH): The risk level.
    - `score` (integer): The score assigned to the user.
    - `type` (string): Form of identification element.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 404: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get Risky Hosts

> Retrieve a list of endpoints with the highest risk score in your environment along with the reason for each score.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Threat Intel Management add-on.

Server: `https://api-yourfqdn`

Tag `System management`

**POST** `/public_api/v1/get_risky_hosts` (post-public_api-v1-get_risky_hosts)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- (object)
Responses:
- 200: OK
  - `reply` (array of object): JSON object containing the query result.
    - `id` (string): Identification value of the type field.
    - `norm_risk_score` (integer, minimum 0, maximum 1000): Normalization of the risk score.
    - `reasons` (array of object): Details describing when and which case name affected the endpoint score.
      - `date created` (string)
      - `description` (string)
      - `points` (integer)
      - `severity` (string)
      - `status` (string)
    - `risk_level` (string, enum: LOW, MED, HIGH): The risk level.
    - `score` (integer): The score assigned to the endpoint.
    - `type` (string): Form of identification element.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]
