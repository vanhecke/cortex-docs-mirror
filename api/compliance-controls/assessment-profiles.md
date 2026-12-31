# Assessment Profiles
Applies to: XSIAM XDR CLOUD
src: xsiam-api/compliance-controls/assessment-profiles, xdr-api/compliance-controls/assessment-profiles, cortex-cloud-api/compliance-controls/assessment-profiles

Operations for managing assessment profiles

## Get assessment profiles

[only XSIAM]

> An assessment profile uses a standard to run scans on an asset group to check whether the assets adhere to the standard.\
> \
> Retrieve compliance assessment profiles with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> An assessment profile uses a standard to run scans on an asset group to check whether the assets adhere to the standard.\
> \
> Retrieve compliance assessment profiles with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> An assessment profile uses a standard to run scans on an asset group to check whether the assets adhere to the standard.\
> \
> Retrieve compliance assessment profiles with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Assessment profiles`

**POST** `/public_api/v1/compliance/get_assessment_profiles` (getAssessmentProfiles)
Request body (application/json, required):
- `GetAssessmentProfilesRequest`
Responses:
- 200: Successfully retrieved assessment profiles
  - `AssessmentProfilesResponse`
- 400: Bad request - invalid input parameters
  - `Error`
- 401: Authentication required
  - `ErrorResponse`
- 403: Access denied - insufficient permissions
  - `ErrorResponse`
- 500: Internal server error
  - `Error`

[only XSIAM XDR]

Schemas:
- `GetAssessmentProfilesRequest` (object)
  - `request_data` (object, required)
    - `filters` (array of `AssessmentProfileFilter`)
    - `search_from` (integer, minimum 0, default `0`): Zero-based index of the first assessment profile to return. Use with `search_to` to page through results. For example, `search_from: 0` starts at the first assessment profile; `search_from: 50` skips the first 50.
    - `search_to` (integer, minimum 1, default `100`): Zero-based index marking the end of the page (exclusive). The response includes assessment profiles from `search_from` up to, but not including, `search_to`. For example, `search_from: 0` and `search_to: 50` returns the first 50 assessment profiles.
    - `sort` (`AssessmentProfileSortObject`)
- `AssessmentProfilesResponse` (object)
  - `reply` (object)
    - `assessment_profiles` (array of `AssessmentProfile`)
    - `result_count` (integer): Number of records matching the filter + paging
    - `total_count` (integer): Total number of records
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong
- `AssessmentProfile` (object)
  - `asset_group_id` (integer): Asset Group ID
  - `asset_group_name` (string): Asset Group name
  - `created_by` (string): Assessment profile creator
  - `creation_time` (string date-time): Assessment profile creation time
  - `description` (string): Description of the assessment profile
  - `enabled` (boolean): Whether the assessment profile is enabled
  - `evaluation_frequency` (string)
  - `id` (string): Assessment profile ID
  - `modification_time` (string date-time): Assessment profile modification time
  - `modified_by` (string): Assesment profile modified by
  - `name` (string): Assessment profile name
  - `report_targets` (array of string email)
  - `report_type` (string): Report type
  - `standard_id` (string): Standard ID
  - `standard_name` (string): Standard name
- `AssessmentProfileFilter` (object)
  - `field` (string): Identifies the assessment profile field the filter should match. Filters are based on the following keywords: - `name`: Assessment profile name - `standard_name` : Standard name - `description`: Assessment profile description - `asset_group_name`: Asset Group name - `created_by`: Creator of the assessment profile - `modified_by`: Modifier of the assessment profile - `id`: Assessment profile ID - `report_type`: Report type - `standard_id`: Standard ID - `creation_time`: Assessment profile's creation time - `modification_time`: Assessment profile's modification time - `enabled`: Whether the assessment profile is enabled - `asset_group_id`: Asset Group ID
  - `operator` (string): Identifies the comparison operator you want to use for this filter. Valid keywords are: `eq` / `neq` / `contains` / `not_contains` - `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`: String `gte`, `lte`, `range`, `relative_timestamp` - `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds `in` - `enabled`: valid values are `yes` or `no` `eq` / `neq` - `asset_group_id`: String
  - `value` (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter
    - oneOf:
      - (string): When the `field` value is one of the following, the `value` is type string: `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`, `asset_group_id`
      - (integer): When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`
      - (enum: yes, no): When the `field` value is one of the following, the `value` is type enum: `enabled`
    - (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter
- `AssessmentProfileSortObject` (object)
  - `field` (string, default `creation_time`, enum: name, category, subcategory, creation_time, created_by, modified_by, modified_ts, id, description, standard_name, standard_id, enabled, asset_group_name, modification_time, report_type): Sort according to this field
  - `keyword` (string, default `asc`, enum: asc, desc): Sort in ascending (`asc`) or descending (`desc`) order

[/only]

[only CLOUD]

Schemas:
- `GetAssessmentProfilesRequest` (object)
  - `request_data` (object, required)
    - `filters` (array of `AssessmentProfileFilter`)
    - `search_from` (integer, minimum 0, default `0`): Zero-based index of the first assessment profile to return. Use with `search_to` to page through results. For example, `search_from: 0` starts at the first assessment profile; `search_from: 50` skips the first 50.
    - `search_to` (integer, minimum 1, default `100`): Zero-based index marking the end of the page (exclusive). The response includes assessment profiles from `search_from` up to, but not including, `search_to`. For example, `search_from: 0` and `search_to: 50` returns the first 50 assessment profiles.
    - `sort` (`AssessmentProfileSortObject`)
- `AssessmentProfilesResponse` (object)
  - `reply` (object)
    - `assessment_profiles` (array of `AssessmentProfile`)
    - `result_count` (integer): Number of records matching the filter + paging
    - `total_count` (integer): Total number of records
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong
- `AssessmentProfile` (object)
  - `asset_group_id` (integer): Asset Group ID
  - `asset_group_name` (string): Asset Group name
  - `created_by` (string): Assessment profile creator
  - `creation_time` (string date-time): Assessment profile creation time
  - `description` (string): Description of the assessment profile
  - `enabled` (boolean): Whether the assessment profile is enabled
  - `evaluation_frequency` (string)
  - `id` (string): Assessment profile ID
  - `modification_time` (string date-time): Assessment profile modification time
  - `modified_by` (string): Assessment profile modified by
  - `name` (string): Assessment profile name
  - `report_targets` (array of string email)
  - `report_type` (string): Report type
  - `standard_id` (string): Standard ID
  - `standard_name` (string): Standard name
- `AssessmentProfileFilter` (object)
  - `field` (string): Identifies the assessment profile field the filter should match. Filters are based on the following keywords: - `name`: Assessment profile name - `standard_name` : Standard name - `description`: Assessment profile description - `asset_group_name`: Asset Group name - `created_by`: Creator of the assessment profile - `modified_by`: Modifier of the assessment profile - `id`: Assessment profile ID - `report_type`: Report type - `standard_id`: Standard ID - `creation_time`: Assessment profile's creation time - `modification_time`: Assessment profile's modification time - `enabled`: Whether the assessment profile is enabled - `asset_group_id`: Asset Group ID
  - `operator` (string): Identifies the comparison operator you want to use for this filter. Valid keywords are: `eq` / `neq` / `contains` / `not_contains` - `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`: String `gte`, `lte`, `range`, `relative_timestamp` - `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds `in` - `enabled`: valid values are `yes` or `no` `eq` / `neq` - `asset_group_id`: String
  - `value` (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter
    - oneOf:
      - (string): When the `field` value is one of the following, the `value` is type string: `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`, `asset_group_id`
      - (integer): When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`
      - (enum: yes, no): When the `field` value is one of the following, the `value` is type enum: `enabled`
    - (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter
- `AssessmentProfileSortObject` (object)
  - `field` (string, default `creation_time`, enum: name, category, subcategory, creation_time, created_by, modified_by, modified_ts, id, description, standard_name, standard_id, enabled, asset_group_name, modification_time, report_type): Sort according to this field
  - `keyword` (string, default `asc`, enum: asc, desc): Sort in ascending (`asc`) or descending (`desc`) order

[/only]

## Get assessment profile by ID

[only XSIAM]

> An assessment profile uses a standard to run scans on an asset group to check whether the assets adhere to the standard.\
> \
> Get details of the assessment profile specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> An assessment profile uses a standard to run scans on an asset group to check whether the assets adhere to the standard.\
> \
> Get details of the assessment profile specified by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> An assessment profile uses a standard to run scans on an asset group to check whether the assets adhere to the standard.\
> \
> Get details of the assessment profile specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Assessment profiles`

**POST** `/public_api/v1/compliance/get_assessment_profile` (getAssessmentProfile)
Request body (application/json, required):
- `request_data` (object)
  - `id` (string, required): Assessment profile ID
Responses:
- 200: Successfully retrieved assessment profile
  - `AssessmentProfileResponse`
- 400: Bad request - invalid input parameters
  - `Error`
- 401: Authentication required
  - `ErrorResponse`
- 403: Access denied - insufficient permissions
  - `ErrorResponse`
- 404: Resource not found
  - `Error`
- 500: Internal server error
  - `Error`

[only XSIAM XDR]

Schemas:
- `AssessmentProfileResponse` ()
  - `AssessmentProfile`
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong
- `AssessmentProfile` (object)
  - `asset_group_id` (integer): Asset Group ID
  - `asset_group_name` (string): Asset Group name
  - `created_by` (string): Assessment profile creator
  - `creation_time` (string date-time): Assessment profile creation time
  - `description` (string): Description of the assessment profile
  - `enabled` (boolean): Whether the assessment profile is enabled
  - `evaluation_frequency` (string)
  - `id` (string): Assessment profile ID
  - `modification_time` (string date-time): Assessment profile modification time
  - `modified_by` (string): Assesment profile modified by
  - `name` (string): Assessment profile name
  - `report_targets` (array of string email)
  - `report_type` (string): Report type
  - `standard_id` (string): Standard ID
  - `standard_name` (string): Standard name

[/only]

[only CLOUD]

Schemas:
- `AssessmentProfileResponse` ()
  - `AssessmentProfile`
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong
- `AssessmentProfile` (object)
  - `asset_group_id` (integer): Asset Group ID
  - `asset_group_name` (string): Asset Group name
  - `created_by` (string): Assessment profile creator
  - `creation_time` (string date-time): Assessment profile creation time
  - `description` (string): Description of the assessment profile
  - `enabled` (boolean): Whether the assessment profile is enabled
  - `evaluation_frequency` (string)
  - `id` (string): Assessment profile ID
  - `modification_time` (string date-time): Assessment profile modification time
  - `modified_by` (string): Assessment profile modified by
  - `name` (string): Assessment profile name
  - `report_targets` (array of string email)
  - `report_type` (string): Report type
  - `standard_id` (string): Standard ID
  - `standard_name` (string): Standard name

[/only]

## Add assessment profile

[only XSIAM]

> Create a custom compliance assessment profile that is tailored to your own business needs and organizational policies.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Create a custom compliance assessment profile that is tailored to your own business needs and organizational policies.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Create a custom compliance assessment profile that is tailored to your own business needs and organizational policies.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Assessment profiles`

[only XSIAM XDR]

**POST** `/public_api/v1/compliance/add_assessment_profile` (addAssessmentProfile)
Request body (application/json, required):
- `request_data` (object, required)
  - `asset_group_id` (string, required): Asset Group ID
  - `description` (string): Description of the assessment profile
  - `evaluation_frequency` (string cron): Assessment report evaluation frequency
  - `profile_name` (string, required): Name of the assessment profile
  - `report_targets` (array of string email): Assessment profile targets
  - `report_type` (string, enum: ALL, PDF, CSV, NONE): Assessment profile repor type. Valid values include: - `ALL` - `PDF` - `CSV` - `NONE`
  - `standard_id` (string, required): Standard ID
Responses:
- 200: Successfully created assessment profile
  - `success` (boolean): Whether the assessment profile creation succeeded
- 400: Bad request - invalid input parameters
  - `Error`
- 401: Authentication required
  - `ErrorResponse`
- 403: Access denied - insufficient permissions
  - `ErrorResponse`
- 409: Conflict - duplicate resource
  - `ErrorResponse`
- 500: Internal server error
  - `Error`

[/only]

[only CLOUD]

**POST** `/public_api/v1/compliance/add_assessment_profile` (addAssessmentProfile)
Request body (application/json, required):
- `request_data` (object, required)
  - `asset_group_id` (string, required): Asset Group ID
  - `description` (string): Description of the assessment profile
  - `evaluation_frequency` (string cron): Assessment report evaluation frequency
  - `profile_name` (string, required): Name of the assessment profile
  - `report_targets` (array of string email): Assessment profile targets
  - `report_type` (string, enum: ALL, PDF, CSV, NONE): Assessment profile report type. Valid values include: - `ALL` - `PDF` - `CSV` - `NONE`
  - `standard_id` (string, required): Standard ID
Responses:
- 200: Successfully created assessment profile
  - `success` (boolean): Whether the assessment profile creation succeeded
- 400: Bad request - invalid input parameters
  - `Error`
- 401: Authentication required
  - `ErrorResponse`
- 403: Access denied - insufficient permissions
  - `ErrorResponse`
- 409: Conflict - duplicate resource
  - `ErrorResponse`
- 500: Internal server error
  - `Error`

[/only]

Schemas:
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong

## Edit assessment profile

[only XSIAM]

> Edit an existing compliance custom assessment profile.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Edit an existing compliance custom assessment profile.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Edit an existing compliance custom assessment profile.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Assessment profiles`

**POST** `/public_api/v1/compliance/edit_assessment_profile` (editAssessmentProfile)
Request body (application/json, required):
- `` (`EditAssessmentProfileRequest`)
Responses:
- 200: Successfully updated assessment profile
  - `success` (boolean)
- 400: Bad request - invalid input parameters
  - `Error`
- 401: Authentication required
  - `ErrorResponse`
- 403: Access denied - insufficient permissions
  - `ErrorResponse`
- 404: Resource not found
  - `Error`
- 409: Conflict - duplicate resource
  - `ErrorResponse`
- 500: Internal server error
  - `Error`

Schemas:
- `EditAssessmentProfileRequest` (object)
  - `request_data` (object, required)
    - `asset_group_id` (integer): Asset group ID
    - `description` (string): Description of the assessment profile
    - `enabled` (): Enable or disable the assessment profile
      - oneOf:
        - (string, enum: yes, no): Whether the assessment profile is enabled. Valid values are: - `yes` - `no`
        - (boolean): Whether the assessment profile is enabled
      - (): Enable or disable the assessment profile
    - `evaluation_frequency` (string cron): Cron expression for assessment report evaluation frequency
    - `id` (string, required): Assessment profile ID
    - `profile_name` (string): Name of the assessment profile
    - `report_targets` (array of string email): List of email addresses for reports
    - `report_type` (string, enum: ALL, PDF, CSV, NONE): Type of reporting. Valid values include: - `ALL` - `PDF` - `CSV` - `NONE`
    - `standard_id` (string): Compliance standard ID
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong

## Delete assessment profile

[only XSIAM]

> Delete an assessment profile specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Delete an assessment profile specified by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Delete an assessment profile specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Assessment profiles`

**POST** `/public_api/v1/compliance/delete_assessment_profile` (deleteAssessmentProfile)
Request body (application/json, required):
- `request_data` (object, required)
  - `id` (string, required): Assessment profile ID
Responses:
- 200: Successfully deleted assessment profile
  - `success` (boolean): Whether the assessment profile deletion succeeded
- 400: Bad request - invalid input parameters
  - `Error`
- 401: Authentication required
  - `ErrorResponse`
- 403: Access denied - insufficient permissions
  - `ErrorResponse`
- 404: Resource not found
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong
