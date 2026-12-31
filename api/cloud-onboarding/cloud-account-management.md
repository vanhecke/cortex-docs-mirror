# Cloud Account Management
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cloud-onboarding/cloud-account-management, xdr-api/cloud-onboarding/cloud-account-management, cortex-cloud-api/cloud-onboarding/cloud-account-management

[only XSIAM XDR]

The cloud account APIs allow you to manage accounts within a specific cloud instance. You can have multiple cloud accounts within one cloud instance. Use these APIs to get the cloud accounts in the specified cloud instance and to enable or disable cloud accounts.

[/only]

[only CLOUD]

APIs for listing, enabling, and disabling cloud accounts within a cloud integration instance.

[/only]

## Get accounts in the specified cloud instances

[only XSIAM]

> List accounts and their details for the specified cloud instance.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR CLOUD]

> List accounts and their details for the specified cloud instance.\
> \
> \*\*Required license:\*\* Cortex

[/only]

Server: `https://api-yourfqdn`

Tag `Cloud account management`

**POST** `/public_api/v1/cloud_onboarding/get_accounts` (postGetAccounts)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `GetAccountsRequestData`
Responses:
- 200: Successful Response
  - `GetAccountsResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

[only XSIAM XDR]

Schemas:
- `GetAccountsRequestData` (object)
  - `request_data` (object): Valid values for the filter field `SEARCH_FIELD` include: - `STATUS` - `ACCOUNT_NAME` - `CLOUD_ACCOUNT_ID` - `ENVIRONMENT` - `TYPE` - `CREATED_AT`
    - `filter_data` (`FilterData`)
    - `instance_id` (string, required): The ID of the cloud instance for which to list accounts. To obtain instance IDs, use [Get Instances](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cloud-onboarding/cloud-instance-management#post-public_api-v1-cloud_onboarding-get_instances).
- `GetAccountsResponse` (object)
  - `reply` (object)
    - `DATA` (array of `AccountItem`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `AccountItem` (object): A single cloud account in the list response.
  - A single cloud account in the list response.
  - `account_name` (string)
  - `account_type` (string, enum: ACCOUNT, ORGANIZATION, MANAGEMENT_GROUP, TENANT, WORKSPACE_DOMAIN, PROJECT, ORGANIZATIONAL_UNIT): Type of the account
  - `cloud_account_id` (string): The cloud service provider account identifier
  - `created_at` (integer int64): Account creation timestamp
  - `environment` (string, enum: NONE, DEVELOPMENT, STAGING, TESTING, PRODUCTION)
  - `status` (string, enum: ENABLED, DISABLED, DELETED)
- `AndPredicate` (object)
  - `AND` (array of `FilterCriteria`): A list of filter criteria to be combined with AND logic
- `FilterCriteria` (object)
  - `SEARCH_FIELD` (string): Specifies the field to filter by.
  - `SEARCH_TYPE` (string): Comparison operator to use with the filter.
  - `SEARCH_VALUE` (): The value to filter by.
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to filter by.
- `FilterData` (object)
  - `filter` (): Filter criteria for the results.
    - oneOf:
      - `AndPredicate`
      - `OrPredicate`
      - (object)
    - (): Filter criteria for the results.
  - `paging` (`Paging`)
  - `sort` (array of `SortCriteria`): Sorting criteria for the results
- `OrPredicate` (object)
  - `OR` (array of `FilterCriteria`): A list of filter criteria to be combined with OR logic
- `Paging` (object)
  - `from` (integer, minimum 0): The starting index for pagination.
  - `to` (integer, minimum 1): The ending index for pagination.
- `SortCriteria` (object)
  - `FIELD` (string): The field to sort by.
  - `ORDER` (string, enum: ASC, DESC): Whether to sort in ascending (`ASC`) order or descending (`DESC`) order.

[/only]

[only CLOUD]

Schemas:
- `GetAccountsRequestData` (object)
  - `request_data` (object): Valid values for the filter field `SEARCH_FIELD` include: - `STATUS` - `ACCOUNT_NAME` - `CLOUD_ACCOUNT_ID` - `ENVIRONMENT` - `TYPE` - `CREATED_AT`
    - `filter_data` (`FilterData`)
    - `instance_id` (string, required): The ID of the cloud instance for which to list accounts. To obtain instance IDs, use [Get all or filtered cloud instances](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cloud-onboarding/cloud-instance-management#post-public_api-v1-cloud_onboarding-get_instances).
- `GetAccountsResponse` (object)
  - `reply` (object)
    - `DATA` (array of `AccountItem`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `AccountItem` (object): A single cloud account in the list response.
  - A single cloud account in the list response.
  - `account_name` (string)
  - `account_type` (string, enum: ACCOUNT, ORGANIZATION, MANAGEMENT_GROUP, TENANT, WORKSPACE_DOMAIN, PROJECT, ORGANIZATIONAL_UNIT): Type of the account
  - `cloud_account_id` (string): The cloud service provider account identifier
  - `created_at` (integer int64): Account creation timestamp
  - `environment` (string, enum: NONE, DEVELOPMENT, STAGING, TESTING, PRODUCTION)
  - `status` (string, enum: ENABLED, DISABLED, DELETED)
- `AndPredicate` (object)
  - `AND` (array of `FilterCriteria`): A list of filter criteria to be combined with AND logic
- `FilterCriteria` (object)
  - `SEARCH_FIELD` (string): Specifies the field to filter by.
  - `SEARCH_TYPE` (string): Comparison operator to use with the filter.
  - `SEARCH_VALUE` (): The value to filter by.
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to filter by.
- `FilterData` (object)
  - `filter` (): Filter criteria for the results.
    - oneOf:
      - `AndPredicate`
      - `OrPredicate`
      - (object)
    - (): Filter criteria for the results.
  - `paging` (`Paging`)
  - `sort` (array of `SortCriteria`): Sorting criteria for the results
- `OrPredicate` (object)
  - `OR` (array of `FilterCriteria`): A list of filter criteria to be combined with OR logic
- `Paging` (object)
  - `from` (integer, minimum 0): The starting index for pagination.
  - `to` (integer, minimum 1): The ending index for pagination.
- `SortCriteria` (object)
  - `FIELD` (string): The field to sort by.
  - `ORDER` (string, enum: ASC, DESC): Whether to sort in ascending (`ASC`) order or descending (`DESC`) order.

[/only]

## Enable or disable cloud accounts

[only XSIAM]

> Enable or disable the specified cloud accounts within a specific cloud instance.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR CLOUD]

> Enable or disable the specified cloud accounts within a specific cloud instance.\
> \
> \*\*Required license:\*\* Cortex

[/only]

Server: `https://api-yourfqdn`

Tag `Cloud account management`

**POST** `/public_api/v1/cloud_onboarding/enable_disable_account` (postEnableDisableAccount)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `EnableDisableAccountRequestData`
Responses:
- 200: Successful Response
  - `EnableDisableAccountResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `EnableDisableAccountRequestData` (object)
  - `request_data` (object)
    - `enable` (boolean, required): Whether to enable (`true`) or disable (`false`) to specified accounts.
    - `ids` (array of string, required): List of account IDs to enable or disable.
    - `instance_id` (string, required): The cloud instance ID where the cloud accounts should be disabled.
- `EnableDisableAccountResponse` (object)
  - `reply` (object)
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

## Get the scan config of a cloud account

[only XSIAM]

> Retrieve the effective scan configuration of a single cloud account, along with the account's environment.\
> \
> The returned \`scan\_config\` reflects the account's own per-module overrides merged over the instance configuration. Modules that the account doesn't override inherit the instance-level configuration.\
> \
> The response always includes all four modules (\`ads\`, \`dspm\`, \`kspm\`, and \`registry\`), and every module includes its effective \`enabled\` value. For \`kspm\` and \`registry\`, \`enabled\` is derived from the instance capability and is read-only. The \`dspm\` module can also include \`data\_assets\_classification\_options\`. The top-level \`is\_overridden\` flag is \`true\` when the account overrides at least one module.\
> \
> The response shape differs from the \`scan\_config\` request body of \`POST /public\_api/v1/cloud\_onboarding/bulk\_set\_account\_scan\_config\`, which accepts \`enabled\` only for \`ads\` and \`dspm\`.\
> \
> Use \`POST /public\_api/v1/cloud\_onboarding/bulk\_set\_account\_scan\_config\` to set overrides and \`POST /public\_api/v1/cloud\_onboarding/bulk\_clear\_account\_scan\_config\` to reset them.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR]

> Retrieve the effective scan configuration of a single cloud account, along with the account's environment.\
> \
> The returned \`scan\_config\` reflects the account's own per-module overrides merged over the instance configuration. Modules that the account doesn't override inherit the instance-level configuration.\
> \
> The response always includes all four modules (\`ads\`, \`dspm\`, \`kspm\`, and \`registry\`), and every module includes its effective \`enabled\` value. For \`kspm\` and \`registry\`, \`enabled\` is derived from the instance capability and is read-only. The \`dspm\` module can also include \`data\_assets\_classification\_options\`. The top-level \`is\_overridden\` flag is \`true\` when the account overrides at least one module.\
> \
> The response shape differs from the \`scan\_config\` request body of \`POST /public\_api/v1/cloud\_onboarding/bulk\_set\_account\_scan\_config\`, which accepts \`enabled\` only for \`ads\` and \`dspm\`.\
> \
> Use \`POST /public\_api/v1/cloud\_onboarding/bulk\_set\_account\_scan\_config\` to set overrides and \`POST /public\_api/v1/cloud\_onboarding/bulk\_clear\_account\_scan\_config\` to reset them.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management.

[/only]

[only CLOUD]

> Retrieve the effective scan configuration of a single cloud account, along with the account's environment.\
> \
> The returned \`scan\_config\` reflects the account's own per-module overrides merged over the instance configuration. Modules that the account doesn't override inherit the instance-level configuration.\
> \
> The response always includes all four modules (\`ads\`, \`dspm\`, \`kspm\`, and \`registry\`), and every module includes its effective \`enabled\` value. For \`kspm\` and \`registry\`, \`enabled\` is derived from the instance capability and is read-only. The \`dspm\` module can also include \`data\_assets\_classification\_options\`. The top-level \`is\_overridden\` flag is \`true\` when the account overrides at least one module.\
> \
> The response shape differs from the \`scan\_config\` request body of \`POST /public\_api/v1/cloud\_onboarding/bulk\_set\_account\_scan\_config\`, which accepts \`enabled\` only for \`ads\` and \`dspm\`.\
> \
> Use \`POST /public\_api/v1/cloud\_onboarding/bulk\_set\_account\_scan\_config\` to set overrides and \`POST /public\_api/v1/cloud\_onboarding/bulk\_clear\_account\_scan\_config\` to reset them.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

[/only]

Server: `https://api-yourfqdn`

Tag `Cloud account management`

**POST** `/public_api/v1/cloud_onboarding/get_account_scan_config` (getAccountScanConfig)
Request body (application/json, required):
- `GetAccountScanConfigRequestData`
Responses:
- 200: Successful Response
  - `GetAccountScanConfigResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `GetAccountScanConfigRequestData` (object)
  - `request_data` (object): Identifies the cloud account whose scan configuration should be retrieved. Both `account_id` and `instance_id` are required.
    - `account_id` (string, required, minLength 1): The cloud account ID whose scan configuration should be retrieved.
    - `instance_id` (string, required, minLength 1): The integration instance ID that owns the account.
- `GetAccountScanConfigResponse` (object): Response containing the account's environment and its effective scan configuration.
  - Response containing the account's environment and its effective scan configuration.
  - `reply` (object): The account's environment and its effective scan configuration.
    - `environment` (string, enum: NONE, DEVELOPMENT, STAGING, TESTING, PRODUCTION): The environment type assigned to the cloud account.
    - `scan_config` (): The effective scan configuration for the account: its own per-module overrides merged over the instance configuration. All four modules are always returned, together with the top-level `is_overridden` flag.
      - allOf:
        - `AccountScanConfigResponse`
      - (): The effective scan configuration for the account: its own per-module overrides merged over the instance configuration. All four modules are always returned, together with the top-level `is_overridden` flag.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `AccountScanConfigResponse` (object): The effective scan configuration of a cloud account, as returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`. This response shape differs from the `AccountScanConfig` request body: - All four modules (`ads`, `dspm`, `kspm`, and `registry`) are always returned. - Every module includes its effective `enabled` value, including `kspm` and `registry`. For `kspm` and `registry`, `enabled` is derived from the instance capability and is read-only. - `dspm` can include `data_assets_classification_options`. - The top-level `is_overridden` flag is always returned.
  - The effective scan configuration of a cloud account, as returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`. This response shape differs from the `AccountScanConfig` request body: - All four modules (`ads`, `dspm`, `kspm`, and `registry`) are always returned. - Every module includes its effective `enabled` value, including `kspm` and `registry`. For `kspm` and `registry`, `enabled` is derived from the instance capability and is read-only. - `dspm` can include `data_assets_classification_options`. - The top-level `is_overridden` flag is always returned.
  - `ads` (object, required): The effective Agentless Disk Scanning configuration for the account.
    - `enabled` (boolean, required): Whether Agentless Disk Scanning is active for this account.
    - `tags` (): The effective tag filter for Agentless Disk Scanning. Returned only when a tag filter is set.
      - allOf:
        - `ScanConfigTags`
      - (): The effective tag filter for Agentless Disk Scanning. Returned only when a tag filter is set.
  - `dspm` (object, required): The effective Data Security Posture Management configuration for the account.
    - `data_assets_classification_options` (): The effective data classification options. Returned only when classification options are set.
      - allOf:
        - `ScanConfigDataClassificationOptions`
      - (): The effective data classification options. Returned only when classification options are set.
    - `enabled` (boolean, required): Whether Data Security Posture Management scanning is active for this account.
  - `is_overridden` (boolean, required): `true` if the account has an override for at least one module. `false` if the account inherits the instance configuration for every module.
  - `kspm` (object, required): The effective Kubernetes Security Posture Management configuration for the account.
    - `enabled` (boolean, required): Whether Kubernetes Security Posture Management is active for this account. Derived from the instance capability. Read-only.
    - `tags` (): The effective tag filter for Kubernetes Security Posture Management. Returned only when a tag filter is set.
      - allOf:
        - `ScanConfigTags`
      - (): The effective tag filter for Kubernetes Security Posture Management. Returned only when a tag filter is set.
  - `registry` (object, required): The effective registry scanning configuration for the account.
    - `enabled` (boolean, required): Whether registry scanning is active for this account. Derived from the instance capability. Read-only.
    - `scope` (object): The effective registry scope filter. Returned only when a registry scope is set.
- `ScanConfigDataClassificationOptions` (object): The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.
  - (any key: object)
    - `dependent_services` (array of string): The dependent data services that are classified together with this service.
    - `enabled` (boolean): Whether data classification is enabled for the service.
    - `interval` (integer): The scan interval for the service, in hours.
    - `name` (string): The data service name.
  - (object): The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.
- `ScanConfigTagEntry` (object): A single key/value tag used by a tag-based scan filter.
  - A single key/value tag used by a tag-based scan filter.
  - `deletable` (boolean): Whether this tag entry can be removed.
  - `key` (string, required, minLength 1): The tag key.
  - `value` (string, required): The tag value.
- `ScanConfigTags` (object): A tag-based scan filter. When `enabled` is `true`, `type` is required.
  - A tag-based scan filter. When `enabled` is `true`, `type` is required.
  - `enabled` (boolean, required): Whether the tag filter is active.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed tags are included in or excluded from scanning. Required when `enabled` is `true`.
  - `values` (array of `ScanConfigTagEntry`): The tags to match.

## Set the scan config of multiple cloud accounts

[only XSIAM]

> Apply one scan configuration to many cloud accounts of a single integration instance. The operation is all-or-nothing: validation runs once up front, and if any account fails nothing is written.\
> \
> Each module section you provide fully replaces that account's existing override for that module. Modules you omit are left untouched. To remove overrides entirely, use \`POST /public\_api/v1/cloud\_onboarding/bulk\_clear\_account\_scan\_config\`.\
> \
> \*\*Module gating:\*\* Only \`ads\` and \`dspm\` accept an \`enabled\` flag, and enabling either requires the matching capability (\`agentless\_disk\_scanning\` or \`data\_security\_posture\_management\`) to be active on the parent instance. The \`kspm\` and \`registry\` modules carry no \`enabled\` flag — their activation is derived from the instance capability.\
> \
> \*\*Override semantics:\*\* A value is stored as an account override only when it differs from the instance configuration. If you send the same \`enabled\`, \`tags\`, or \`scope\` value as the instance, the account keeps inheriting that value from the instance. Setting \`enabled\` to \`false\` excludes an account that the instance includes, but setting \`enabled\` to \`true\` doesn't include an account that the instance \`entities\_scope\` excludes.\
> \
> \*\*DSPM data classification:\*\* To enable or disable data classification per data service for the listed accounts, send \`dspm.data\_assets\_classification\_options\`. The map you send replaces the account's whole classification map. Get the current map from \`scan\_config.dspm.data\_assets\_classification\_options\` in the \`POST /public\_api/v1/cloud\_onboarding/get\_account\_scan\_config\` response, change only the values you need, and send the whole map back. The map must list exactly the data services in the instance default, each with the same \`name\`. If the instance has no default classification map, the request fails with HTTP 400.\
> \
> \*\*Batch limits:\*\* \`account\_ids\` must be non-empty and contain at most 500 IDs. Duplicate IDs are removed before processing. Blank or whitespace-only IDs are rejected.\
> \
> \{% hint style="warning" %\}\
> Only one bulk account scan-config operation (\`bulk\_set\_account\_scan\_config\` or \`bulk\_clear\_account\_scan\_config\`) can run against a given instance at a time. A concurrent request isn't queued. It fails immediately with HTTP 400 and the message "another scan-config operation is in progress for this connector". Instance edits, such as \`edit\_instance\`, don't take this lock.\
> \{% endhint %\}\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR]

> Apply one scan configuration to many cloud accounts of a single integration instance. The operation is all-or-nothing: validation runs once up front, and if any account fails nothing is written.\
> \
> Each module section you provide fully replaces that account's existing override for that module. Modules you omit are left untouched. To remove overrides entirely, use \`POST /public\_api/v1/cloud\_onboarding/bulk\_clear\_account\_scan\_config\`.\
> \
> \*\*Module gating:\*\* Only \`ads\` and \`dspm\` accept an \`enabled\` flag, and enabling either requires the matching capability (\`agentless\_disk\_scanning\` or \`data\_security\_posture\_management\`) to be active on the parent instance. The \`kspm\` and \`registry\` modules carry no \`enabled\` flag — their activation is derived from the instance capability.\
> \
> \*\*Override semantics:\*\* A value is stored as an account override only when it differs from the instance configuration. If you send the same \`enabled\`, \`tags\`, or \`scope\` value as the instance, the account keeps inheriting that value from the instance. Setting \`enabled\` to \`false\` excludes an account that the instance includes, but setting \`enabled\` to \`true\` doesn't include an account that the instance \`entities\_scope\` excludes.\
> \
> \*\*DSPM data classification:\*\* To enable or disable data classification per data service for the listed accounts, send \`dspm.data\_assets\_classification\_options\`. The map you send replaces the account's whole classification map. Get the current map from \`scan\_config.dspm.data\_assets\_classification\_options\` in the \`POST /public\_api/v1/cloud\_onboarding/get\_account\_scan\_config\` response, change only the values you need, and send the whole map back. The map must list exactly the data services in the instance default, each with the same \`name\`. If the instance has no default classification map, the request fails with HTTP 400.\
> \
> \*\*Batch limits:\*\* \`account\_ids\` must be non-empty and contain at most 500 IDs. Duplicate IDs are removed before processing. Blank or whitespace-only IDs are rejected.\
> \
> \{% hint style="warning" %\}\
> Only one bulk account scan-config operation (\`bulk\_set\_account\_scan\_config\` or \`bulk\_clear\_account\_scan\_config\`) can run against a given instance at a time. A concurrent request isn't queued. It fails immediately with HTTP 400 and the message "another scan-config operation is in progress for this connector". Instance edits, such as \`edit\_instance\`, don't take this lock.\
> \{% endhint %\}\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management.

[/only]

[only CLOUD]

> Apply one scan configuration to many cloud accounts of a single integration instance. The operation is all-or-nothing: validation runs once up front, and if any account fails nothing is written.\
> \
> Each module section you provide fully replaces that account's existing override for that module. Modules you omit are left untouched. To remove overrides entirely, use \`POST /public\_api/v1/cloud\_onboarding/bulk\_clear\_account\_scan\_config\`.\
> \
> \*\*Module gating:\*\* Only \`ads\` and \`dspm\` accept an \`enabled\` flag, and enabling either requires the matching capability (\`agentless\_disk\_scanning\` or \`data\_security\_posture\_management\`) to be active on the parent instance. The \`kspm\` and \`registry\` modules carry no \`enabled\` flag — their activation is derived from the instance capability.\
> \
> \*\*Override semantics:\*\* A value is stored as an account override only when it differs from the instance configuration. If you send the same \`enabled\`, \`tags\`, or \`scope\` value as the instance, the account keeps inheriting that value from the instance. Setting \`enabled\` to \`false\` excludes an account that the instance includes, but setting \`enabled\` to \`true\` doesn't include an account that the instance \`entities\_scope\` excludes.\
> \
> \*\*DSPM data classification:\*\* To enable or disable data classification per data service for the listed accounts, send \`dspm.data\_assets\_classification\_options\`. The map you send replaces the account's whole classification map. Get the current map from \`scan\_config.dspm.data\_assets\_classification\_options\` in the \`POST /public\_api/v1/cloud\_onboarding/get\_account\_scan\_config\` response, change only the values you need, and send the whole map back. The map must list exactly the data services in the instance default, each with the same \`name\`. If the instance has no default classification map, the request fails with HTTP 400.\
> \
> \*\*Batch limits:\*\* \`account\_ids\` must be non-empty and contain at most 500 IDs. Duplicate IDs are removed before processing. Blank or whitespace-only IDs are rejected.\
> \
> \{% hint style="warning" %\}\
> Only one bulk account scan-config operation (\`bulk\_set\_account\_scan\_config\` or \`bulk\_clear\_account\_scan\_config\`) can run against a given instance at a time. A concurrent request isn't queued. It fails immediately with HTTP 400 and the message "another scan-config operation is in progress for this connector". Instance edits, such as \`edit\_instance\`, don't take this lock.\
> \{% endhint %\}\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

[/only]

Server: `https://api-yourfqdn`

Tag `Cloud account management`

**POST** `/public_api/v1/cloud_onboarding/bulk_set_account_scan_config` (bulkSetAccountScanConfig)
Request body (application/json, required):
- `BulkSetAccountScanConfigRequestData`
Responses:
- 200: Successful Response
  - `BulkAccountScanConfigResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `BulkSetAccountScanConfigRequestData` (object)
  - `request_data` (object): The accounts to update and the scan configuration to apply to all of them. The operation is all-or-nothing.
    - `account_ids` (array of string, required, minItems 1, maxItems 500, items minLength 1, items pattern `\S`): The cloud account IDs to update. Must be non-empty and contain at most 500 IDs. Duplicates are removed before processing. Blank or whitespace-only IDs are rejected.
    - `instance_id` (string, required, minLength 1): The integration instance ID that owns the accounts.
    - `scan_config` (required): The scan configuration to apply to every listed account.
      - allOf:
        - `AccountScanConfig`
      - (): The scan configuration to apply to every listed account.
- `BulkAccountScanConfigResponse` (object): Response returned when the bulk scan configuration operation succeeds for every listed account.
  - Response returned when the bulk scan configuration operation succeeds for every listed account.
  - `reply` (object): The main payload of the response, containing operation-specific data.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `AccountScanConfig` (object): Per-account scan configuration. Each module block you provide fully replaces that account's override for that module; an omitted module is left untouched. Only `ads` and `dspm` accept an `enabled` flag. The `kspm` and `registry` modules carry no `enabled` flag — their activation is derived from the instance capability. The `entities_scope` and `regions` dimensions are instance-level only and cannot be set per account. An account value is stored as an override only when it differs from the instance configuration. Sending the same `enabled`, `tags`, or `scope` value as the instance leaves the account inheriting from the instance. Setting `enabled` to `false` excludes an account that the instance includes, but setting `enabled` to `true` doesn't include an account that the instance `entities_scope` excludes. The `dspm.data_assets_classification_options` map is stored as an account override only when it differs from the instance default. If it matches the instance default, or differs only in `dependent_services`, the account keeps inheriting the instance map. This schema describes the request body. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, see `AccountScanConfigResponse`.
  - Per-account scan configuration. Each module block you provide fully replaces that account's override for that module; an omitted module is left untouched. Only `ads` and `dspm` accept an `enabled` flag. The `kspm` and `registry` modules carry no `enabled` flag — their activation is derived from the instance capability. The `entities_scope` and `regions` dimensions are instance-level only and cannot be set per account. An account value is stored as an override only when it differs from the instance configuration. Sending the same `enabled`, `tags`, or `scope` value as the instance leaves the account inheriting from the instance. Setting `enabled` to `false` excludes an account that the instance includes, but setting `enabled` to `true` doesn't include an account that the instance `entities_scope` excludes. The `dspm.data_assets_classification_options` map is stored as an account override only when it differs from the instance default. If it matches the instance default, or differs only in `dependent_services`, the account keeps inheriting the instance map. This schema describes the request body. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, see `AccountScanConfigResponse`.
  - `ads` (object): Agentless Disk Scanning configuration for the account.
    - `enabled` (boolean, required): Whether Agentless Disk Scanning is active for this account. Required when the `ads` block is provided. Enabling requires the `agentless_disk_scanning` capability to be active on the instance.
    - `tags` (): Narrows which hosts Agentless Disk Scanning scans for this account, using tag rules.
      - allOf:
        - `ScanConfigTags`
      - (): Narrows which hosts Agentless Disk Scanning scans for this account, using tag rules.
  - `dspm` (object): Data Security Posture Management configuration for the account.
    - `data_assets_classification_options` (): Enables or disables data classification per data service for this account. Replaces the account's whole classification map. If you send the `dspm` block without this field, the account inherits the instance default classification map.
      - allOf:
        - `AccountScanConfigDataClassificationOptions`
      - (): Enables or disables data classification per data service for this account. Replaces the account's whole classification map. If you send the `dspm` block without this field, the account inherits the instance default classification map.
    - `enabled` (boolean, required): Whether Data Security Posture Management scanning is active for this account. Required when the `dspm` block is provided. Enabling requires the `data_security_posture_management` capability to be active on the instance.
  - `kspm` (object): Kubernetes Security Posture Management configuration for the account. Activation is derived from the instance capability, so this module carries no `enabled` flag.
    - `tags` (): Narrows which resources Kubernetes Security Posture Management scans for this account, using tag rules.
      - allOf:
        - `ScanConfigTags`
      - (): Narrows which resources Kubernetes Security Posture Management scans for this account, using tag rules.
  - `registry` (object): Registry scanning configuration for the account. Activation is derived from the instance capability, so this module carries no `enabled` flag.
    - `scope` (object): Narrows which registries are scanned for this account.
      - `enabled` (boolean, required): Whether the registry scope filter is active.
      - `filter_data` (array of object): The registry filter definitions to apply.
- `AccountScanConfigDataClassificationOptions` (object): The Data Security Posture Management data classification options to apply to a cloud account, keyed by data service ID. Service IDs vary by cloud provider and instance. The whole map is replaced. Follow these rules: - List exactly the data services in the instance default. A missing or extra service returns HTTP 400. - Give each service the same `name` as in the instance default. - If the instance has no default classification map, this field is rejected with HTTP 400. To build the map, call `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, take `scan_config.dspm.data_assets_classification_options` as is, change only the values you need, and send the whole map back. The example is for an instance whose default map has only `MYSQL` and `S3_BUCKET`.
  - (any key: object)
    - `dependent_services` (array of string): Optional. The dependent data services to classify together with this service. Each value must come from this service's `dependent_services` list in the instance default.
    - `enabled` (boolean, required): Whether data classification is enabled for the service.
    - `interval` (integer, required, minimum 1): The scan interval for the service, in hours.
    - `name` (string, required): The data service name. Must match the name of this service in the instance default.
  - (object): The Data Security Posture Management data classification options to apply to a cloud account, keyed by data service ID. Service IDs vary by cloud provider and instance. The whole map is replaced. Follow these rules: - List exactly the data services in the instance default. A missing or extra service returns HTTP 400. - Give each service the same `name` as in the instance default. - If the instance has no default classification map, this field is rejected with HTTP 400. To build the map, call `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, take `scan_config.dspm.data_assets_classification_options` as is, change only the values you need, and send the whole map back. The example is for an instance whose default map has only `MYSQL` and `S3_BUCKET`.
- `ScanConfigTagEntry` (object): A single key/value tag used by a tag-based scan filter.
  - A single key/value tag used by a tag-based scan filter.
  - `deletable` (boolean): Whether this tag entry can be removed.
  - `key` (string, required, minLength 1): The tag key.
  - `value` (string, required): The tag value.
- `ScanConfigTags` (object): A tag-based scan filter. When `enabled` is `true`, `type` is required.
  - A tag-based scan filter. When `enabled` is `true`, `type` is required.
  - `enabled` (boolean, required): Whether the tag filter is active.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed tags are included in or excluded from scanning. Required when `enabled` is `true`.
  - `values` (array of `ScanConfigTagEntry`): The tags to match.

## Clear the scan config of multiple cloud accounts

[only XSIAM]

> Clear all per-module scan configuration overrides for many cloud accounts of a single integration instance, so that each account inherits the instance default configuration. The operation is all-or-nothing: if any account fails nothing is written.\
> \
> This clears every module override at once. To replace specific module overrides instead of removing them, use \`POST /public\_api/v1/cloud\_onboarding/bulk\_set\_account\_scan\_config\`.\
> \
> \*\*Batch limits:\*\* \`account\_ids\` must be non-empty and contain at most 500 IDs. Duplicate IDs are removed before processing. Blank or whitespace-only IDs are rejected.\
> \
> \{% hint style="warning" %\}\
> Only one bulk account scan-config operation (\`bulk\_set\_account\_scan\_config\` or \`bulk\_clear\_account\_scan\_config\`) can run against a given instance at a time. A concurrent request isn't queued. It fails immediately with HTTP 400 and the message "another scan-config operation is in progress for this connector". Instance edits, such as \`edit\_instance\`, don't take this lock.\
> \{% endhint %\}\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR]

> Clear all per-module scan configuration overrides for many cloud accounts of a single integration instance, so that each account inherits the instance default configuration. The operation is all-or-nothing: if any account fails nothing is written.\
> \
> This clears every module override at once. To replace specific module overrides instead of removing them, use \`POST /public\_api/v1/cloud\_onboarding/bulk\_set\_account\_scan\_config\`.\
> \
> \*\*Batch limits:\*\* \`account\_ids\` must be non-empty and contain at most 500 IDs. Duplicate IDs are removed before processing. Blank or whitespace-only IDs are rejected.\
> \
> \{% hint style="warning" %\}\
> Only one bulk account scan-config operation (\`bulk\_set\_account\_scan\_config\` or \`bulk\_clear\_account\_scan\_config\`) can run against a given instance at a time. A concurrent request isn't queued. It fails immediately with HTTP 400 and the message "another scan-config operation is in progress for this connector". Instance edits, such as \`edit\_instance\`, don't take this lock.\
> \{% endhint %\}\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management.

[/only]

[only CLOUD]

> Clear all per-module scan configuration overrides for many cloud accounts of a single integration instance, so that each account inherits the instance default configuration. The operation is all-or-nothing: if any account fails nothing is written.\
> \
> This clears every module override at once. To replace specific module overrides instead of removing them, use \`POST /public\_api/v1/cloud\_onboarding/bulk\_set\_account\_scan\_config\`.\
> \
> \*\*Batch limits:\*\* \`account\_ids\` must be non-empty and contain at most 500 IDs. Duplicate IDs are removed before processing. Blank or whitespace-only IDs are rejected.\
> \
> \{% hint style="warning" %\}\
> Only one bulk account scan-config operation (\`bulk\_set\_account\_scan\_config\` or \`bulk\_clear\_account\_scan\_config\`) can run against a given instance at a time. A concurrent request isn't queued. It fails immediately with HTTP 400 and the message "another scan-config operation is in progress for this connector". Instance edits, such as \`edit\_instance\`, don't take this lock.\
> \{% endhint %\}\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

[/only]

Server: `https://api-yourfqdn`

Tag `Cloud account management`

**POST** `/public_api/v1/cloud_onboarding/bulk_clear_account_scan_config` (bulkClearAccountScanConfig)
Request body (application/json, required):
- `BulkClearAccountScanConfigRequestData`
Responses:
- 200: Successful Response
  - `BulkAccountScanConfigResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `BulkClearAccountScanConfigRequestData` (object)
  - `request_data` (object): The accounts whose scan configuration overrides should be cleared so that they inherit the instance default. The operation is all-or-nothing.
    - `account_ids` (array of string, required, minItems 1, maxItems 500, items minLength 1, items pattern `\S`): The cloud account IDs to clear. Must be non-empty and contain at most 500 IDs. Duplicates are removed before processing. Blank or whitespace-only IDs are rejected.
    - `instance_id` (string, required, minLength 1): The integration instance ID that owns the accounts.
- `BulkAccountScanConfigResponse` (object): Response returned when the bulk scan configuration operation succeeds for every listed account.
  - Response returned when the bulk scan configuration operation succeeds for every listed account.
  - `reply` (object): The main payload of the response, containing operation-specific data.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
