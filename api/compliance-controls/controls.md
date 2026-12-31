# Controls
Applies to: XSIAM XDR CLOUD
src: xsiam-api/compliance-controls/controls, xdr-api/compliance-controls/controls, cortex-cloud-api/compliance-controls/controls

Operations for managing compliance controls

## Get compliance controls (v1)

[only XSIAM]

> Compliance controls are measures related to the standard that ensure compliance and mitigate risks. Controls are built from one or more rules, the specific checks that run on an asset. Controls can be grouped into categories, for example RBAC and Pod security.\
> \
> Retrieve compliance control details with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Compliance controls are measures related to the standard that ensure compliance and mitigate risks. Controls are built from one or more rules, the specific checks that run on an asset. Controls can be grouped into categories, for example RBAC and Pod security.\
> \
> Retrieve compliance control details with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Compliance controls are measures related to the standard that ensure compliance and mitigate risks. Controls are built from one or more rules, the specific checks that run on an asset. Controls can be grouped into categories, for example RBAC and Pod security.\
> \
> Retrieve compliance control details with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Controls`

**POST** `/public_api/v1/compliance/get_controls` (getControls)
Request body (application/json):
- `request_data` (object)
  - `filters` (array of `Filter`)
  - `search_from` (integer, minimum 0, default `0`): Integer representing the starting offset within the query result set from which you want compliance controls returned. Compliance controls are returned as a zero-based list. Any compliance control indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer, minimum 1, default `100`): Integer representing the end offset within the result set after which you do not want compliance controls returned. Compliance controls in the compliance control list that are indexed higher than this value are not returned in the final results set. Defaults to >100, which returns all compliance controls to the end of the list.
  - `sort` (object)
    - `field` (string, default `creation_time`, enum: name, category, subcategory, creation_time, created_by, modified_by, modification_time, id): Sort according to this field
    - `keyword` (string, default `asc`, enum: asc, desc): Sort in ascending (`asc`) or descending (`desc`) order
Responses:
- 200: Successfully retrieved controls
  - `reply` (object)
    - `controls` (array of `Control`)
    - `result_count` (integer): Number of controls matching filters + paging
    - `total_count` (integer): Total number of controls
- 400: Bad request - invalid input parameters
  - `Error`
- 500: Internal server error
  - `Error`

[only XSIAM XDR]

Schemas:
- `Filter` (object)
  - `field` (string, required, enum: name, category, subcategory, is_custom, creation_time, created_by, modified_by, modification_time, id, description): Identifies the compliance control field the filter should match. Filters are based on the following keywords: - `name`: Compliance control name - `category` : Compliance control category - `subcategory`: Compliance control subcategory - `description`: Compliance control description - `created_by`: Creator of the compliance control - `modified_by`: Modifier of the compliance control - `id`: Compliance control ID - `creation_time`: Compliance control's creation time - `modification_time`: Compliance control's modification time - `is_custom`: Whether the compliance control is custom
  - `operator` (required, enum: eq, neq, contains, not_contains, gte, lte, range, relative_timestamp, in): Identifies the comparison operator you want to use for this filter. Valid keywords are: `eq` / `neq` / `contains` / `not_contains`: - `name`, `category`, `subcategory`, `created_by`, `modified_by`, `id`, `description`: String `gte`, `lte`, `range`, `relative_timestamp`: - `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds `in`: - `is_custom`: valid values are `yes` or `no`
  - `value` (required): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
    - oneOf:
      - (string): When the `field` value is one of the following, the `value` is type string: `name`, `category`, `subcategory`, `created_by`, `modified_by`, `id`, `description`
      - (integer): When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`
      - (enum: yes, no): When the `field` value is one of the following, the `value` is type enum: `is_custom`
    - (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
- `Control` (object)
  - `category` (string): Compliance control category
  - `created_by` (string): User who created the control
  - `creation_time` (integer int64): Creation timestamp
  - `description` (string): Description of the ompliance control
  - `id` (string): Compliance control ID
  - `is_custom` (boolean): Whether this is a custom control
  - `modification_time` (integer int64): Last modification timestamp
  - `modified_by` (string): User who last modified the control
  - `name` (string): Compliance control name
  - `subcategory` (string): Compliance control subcategory
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

[/only]

[only CLOUD]

Schemas:
- `Filter` (object)
  - `field` (string, required, enum: name, category, subcategory, is_custom, creation_time, created_by, modified_by, modification_time, id, description): Identifies the compliance control field the filter should match. Filters are based on the following keywords: - `name`: Compliance control name - `category` : Compliance control category - `subcategory`: Compliance control subcategory - `description`: Compliance control description - `created_by`: Creator of the compliance control - `modified_by`: Modifier of the compliance control - `id`: Compliance control ID - `creation_time`: Compliance control's creation time - `modification_time`: Compliance control's modification time - `is_custom`: Whether the compliance control is custom
  - `operator` (required, enum: eq, neq, contains, not_contains, gte, lte, range, relative_timestamp, in): Identifies the comparison operator you want to use for this filter. Valid keywords are: `eq` / `neq` / `contains` / `not_contains`: - `name`, `category`, `subcategory`, `created_by`, `modified_by`, `id`, `description`: String `gte`, `lte`, `range`, `relative_timestamp`: - `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds `in`: - `is_custom`: valid values are `yes` or `no`
  - `value` (required): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
    - oneOf:
      - (string): When the `field` value is one of the following, the `value` is type string: `name`, `category`, `subcategory`, `created_by`, `modified_by`, `id`, `description`
      - (integer): When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`
      - (enum: yes, no): When the `field` value is one of the following, the `value` is type enum: `is_custom`
    - (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
- `Control` (object)
  - `category` (string): Compliance control category
  - `created_by` (string): User who created the control
  - `creation_time` (integer int64): Creation timestamp
  - `description` (string): Description of the compliance control
  - `id` (string): Compliance control ID
  - `is_custom` (boolean): Whether this is a custom control
  - `modification_time` (integer int64): Last modification timestamp
  - `modified_by` (string): User who last modified the control
  - `name` (string): Compliance control name
  - `subcategory` (string): Compliance control subcategory
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

[/only]

## Get compliance control by ID (v1)

[only XSIAM]

> Get details of the compliance control specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Get details of the compliance control specified by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Get details of the compliance control specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Controls`

**POST** `/public_api/v1/compliance/get_control` (getControl)
Request body (application/json, required):
- `request_data` (object, required)
  - `id` (string, required): Compliance control ID
Responses:
- 200: Successfully retrieved control
  - `control` (object)
    - `ADDITIONAL_DATA` (array of object)
    - `AUDIT_PROCEDURE` (null)
    - `AUTOMATION_STATUS` (string)
    - `CATEGORY` (string)
    - `CATEGORY_DESCRIPTION` (string)
    - `COMPLIANCE_RULES` (array of object)
    - `CONTROL_ID` (string)
    - `CONTROL_NAME` (string)
    - `CREATED_BY` (string)
    - `DESCRIPTION` (string)
    - `ENABLED` (boolean)
    - `IMPACT` (null)
    - `INSERTION_TIME` (integer)
    - `IS_CUSTOM` (boolean)
    - `MITIGATION` (null)
    - `MODIFICATION_TIME` (integer)
    - `MODIFIED_BY` (null)
    - `REVISION` (string)
    - `RULES` (integer)
    - `SEVERITY` (string)
    - `STANDARDS` (array of string)
    - `STATUS` (string)
    - `SUBCATEGORY` (string)
    - `SUBCATEGORY_DESCRIPTION` (string)
    - `SUPPORTED` (boolean)
- 400: Bad request - invalid input parameters
  - `Error`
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

## Add new control (v1)

[only XSIAM]

> Create a custom compliance control.\
> \
> \*\*Custom categories:\*\* The \`category\` and \`subcategory\` fields accept free-text values. If a value matches an existing category or subcategory, the control is associated with it. Otherwise, the API automatically creates a new category or subcategory. Since these fields accept free-text values, typos can unintentionally create new categories or subcategories instead of triggering an error. The API normalizes category and subcategory values to Title Case before storing them. For example, \`my custom category\` becomes \`My Custom Category\`.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Create a custom compliance control.\
> \
> \*\*Custom categories:\*\* The \`category\` and \`subcategory\` fields accept free-text values. If a value matches an existing category or subcategory, the control is associated with it. Otherwise, the API automatically creates a new category or subcategory. Since these fields accept free-text values, typos can unintentionally create new categories or subcategories instead of triggering an error. The API normalizes category and subcategory values to Title Case before storing them. For example, \`my custom category\` becomes \`My Custom Category\`.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Create a custom compliance control.\
> \
> \*\*Custom categories:\*\* The \`category\` and \`subcategory\` fields accept free-text values. If a value matches an existing category or subcategory, the control is associated with it. Otherwise, the API automatically creates a new category or subcategory. Since these fields accept free-text values, typos can unintentionally create new categories or subcategories instead of triggering an error. The API normalizes category and subcategory values to Title Case before storing them. For example, \`my custom category\` becomes \`My Custom Category\`.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Controls`

**POST** `/public_api/v1/compliance/add_control` (addControl)
Request body (application/json, required):
- `request_data` (object, required)
  - `category` (string, required, maxLength 300): Category of the control. Free-text values are allowed. If the category exists, the control is attached to it; otherwise the new category is created. The category value is normalized to Title Case before storage.
  - `category_description` (string, maxLength 3000): Description of the category.
  - `control_name` (string, required): Name of the compliance control
  - `description` (string): Description of the compliance control
  - `subcategory` (string, maxLength 300): Subcategory of the control. Free-text values are allowed. If the subcategory exists, the control is attached to it; otherwise the new subcategory is created. The subcategory value is normalized to Title Case before storage.
  - `subcategory_description` (string, maxLength 3000): Description of the subcategory.
Responses:
- 200: Control added successfully
  - `success` (boolean): Whether the compliance control creation was successful
- 400: Bad request - invalid input parameters
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

## Edit existing control (v1)

[only XSIAM]

> Edit an existing compliance custom compliance control.\
> \
> \*\*Custom categories:\*\* The \`category\` and \`subcategory\` fields accept free-text values. If a value matches an existing category or subcategory, the control is associated with it. Otherwise, the API automatically creates a new category or subcategory. Since these fields accept free-text values, typos can unintentionally create new categories or subcategories instead of triggering an error. The API normalizes category and subcategory values to Title Case before storing them. For example, \`my custom category\` becomes \`My Custom Category\`.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Edit an existing compliance custom compliance control.\
> \
> \*\*Custom categories:\*\* The \`category\` and \`subcategory\` fields accept free-text values. If a value matches an existing category or subcategory, the control is associated with it. Otherwise, the API automatically creates a new category or subcategory. Since these fields accept free-text values, typos can unintentionally create new categories or subcategories instead of triggering an error. The API normalizes category and subcategory values to Title Case before storing them. For example, \`my custom category\` becomes \`My Custom Category\`.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Edit an existing compliance custom compliance control.\
> \
> \*\*Custom categories:\*\* The \`category\` and \`subcategory\` fields accept free-text values. If a value matches an existing category or subcategory, the control is associated with it. Otherwise, the API automatically creates a new category or subcategory. Since these fields accept free-text values, typos can unintentionally create new categories or subcategories instead of triggering an error. The API normalizes category and subcategory values to Title Case before storing them. For example, \`my custom category\` becomes \`My Custom Category\`.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Controls`

**POST** `/public_api/v1/compliance/edit_control` (editControl)
Request body (application/json, required):
- `request_data` (object, required)
  - `category` (string, maxLength 300): Category of the control. Free-text values are allowed. If the category exists, the control is attached to it; otherwise the new category is created. The category value is normalized to Title Case before storage.
  - `category_description` (string, maxLength 3000): Description of the category.
  - `control_name` (string): Name of the compliance control
  - `description` (string): Description of the compliance control
  - `id` (string, required): Compliance control ID
  - `subcategory` (string, maxLength 300): Subcategory of the control. Free-text values are allowed. If the subcategory exists, the control is attached to it; otherwise the new subcategory is created. The subcategory value is normalized to Title Case before storage.
  - `subcategory_description` (string, maxLength 3000): Description of the subcategory.
Responses:
- 200: Control updated successfully
  - `success` (boolean): Whether the custom compliance control was edited successfully
- 400: Bad request - invalid input parameters
  - `Error`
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

## Delete control (v1)

[only XSIAM]

> Delete a compliance control specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Delete a compliance control specified by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Delete a compliance control specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Controls`

**POST** `/public_api/v1/compliance/delete_control` (deleteControl)
Request body (application/json, required):
- `request_data` (object, required)
  - `id` (string, required): Compliance control ID
Responses:
- 200: Control deleted successfully
  - `success` (boolean): Whether the compliance control was successfully deleted
- 400: Bad request - invalid input parameters
  - `Error`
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

## Get control by revision (v1)

[only XSIAM]

> Get details of the compliance control specified by its revision ID, including inactive controls.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Get details of the compliance control specified by its revision ID, including inactive controls.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Get details of the compliance control specified by its revision ID, including inactive controls.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Controls`

**POST** `/public_api/v1/compliance/get_control_by_revision` (getControlByRevision)
Request body (application/json, required):
- `request_data` (object, required)
  - `control_revision` (string, required): Control revision ID
Responses:
- 200: Successfully retrieved control
  - `reply` (object)
    - `control` (`Control`)
- 400: Bad request - invalid input parameters
  - `Error`
- 404: Resource not found
  - `Error`
- 500: Internal server error
  - `Error`

[only XSIAM XDR]

Schemas:
- `Control` (object)
  - `category` (string): Compliance control category
  - `created_by` (string): User who created the control
  - `creation_time` (integer int64): Creation timestamp
  - `description` (string): Description of the ompliance control
  - `id` (string): Compliance control ID
  - `is_custom` (boolean): Whether this is a custom control
  - `modification_time` (integer int64): Last modification timestamp
  - `modified_by` (string): User who last modified the control
  - `name` (string): Compliance control name
  - `subcategory` (string): Compliance control subcategory
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

[/only]

[only CLOUD]

Schemas:
- `Control` (object)
  - `category` (string): Compliance control category
  - `created_by` (string): User who created the control
  - `creation_time` (integer int64): Creation timestamp
  - `description` (string): Description of the compliance control
  - `id` (string): Compliance control ID
  - `is_custom` (boolean): Whether this is a custom control
  - `modification_time` (integer int64): Last modification timestamp
  - `modified_by` (string): User who last modified the control
  - `name` (string): Compliance control name
  - `subcategory` (string): Compliance control subcategory
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

[/only]
