# Standards
Applies to: XSIAM XDR CLOUD
src: xsiam-api/compliance-controls/standards, xdr-api/compliance-controls/standards, cortex-cloud-api/compliance-controls/standards

Operations for managing standards

## Get compliance standards (v1)

[only XSIAM]

> Retrieve compliance standards with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of standards from the start of the result set\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Retrieve compliance standards with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of standards from the start of the result set\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Retrieve compliance standards with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Standards`

**POST** `/public_api/v1/compliance/get_standards` (getStandards)
Request body (application/json):
- `request_data` (object)
  - `filters` (array of `StandardFilter`): Array of filter conditions
  - `search_from` (integer, minimum 0, default `0`): Zero-based index of the first standard to return. Use with `search_to` to page through results. For example, `search_from: 0` starts at the first standard; `search_from: 50` skips the first 50.
  - `search_to` (integer, minimum 1, default `100`): Zero-based index marking the end of the page (exclusive). The response includes standards from `search_from` up to, but not including, `search_to`. For example, `search_from: 0` and `search_to: 50` returns the first 50 standards.
  - `sort` (object)
    - `field` (string, default `creation_time`, enum: name, creation_time, created_by, id, insertion_time): Field to sort by
    - `keyword` (string, default `asc`, enum: asc, desc): Sort order
Responses:
- 200: Successfully retrieved standards
  - `result_count` (integer): Number of standards matching the filter criteria + paging
  - `standards` (array of `Standard`)
  - `total_count` (integer): Total number of standards in the system
- 400: Bad request - invalid input parameters
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `StandardFilter` (object)
  - `field` (string, required, enum: name, id, publisher, is_custom, insertion_time, created_by, labels): Identifies the compliance standard field the filter should match. Filters are based on the following keywords: - `name`: Compliance standard name - `id`: Compliance standard ID - `publisher`: Compliance standard publisher - `created_by`: User who created the compliance standard - `insertion_time`: When the compliance standard was created - `is_custom`: Whether the compliance standard is custom - `labels`: Compliance standard labels
  - `operator` (required, enum: eq, neq, contains, not_contains, gte, lte, range, relative_timestamp, in): Identifies the comparison operator you want to use for this filter. Valid keywords are: `eq` / `neq` / `contains` / `not_contains`: - `name`, `id`, `publisher`, `created_by`: String `gte` / `lte` / `range` / `relative_timestamp`: - `insertion_time``: Integer in timestamp epoch milliseconds `in`: - `is_custom`: Enum with possible values of `yes` or `no` `contains` / `not_contains`: - `labels`: Array of strings
  - `value` (required): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
    - oneOf:
      - (string): When the `field` value is one of the following, the `value` is type string: `name`, `id`, `publisher`, `created_by`
      - (integer): When the `field` value is one of the following, the `value` is type integer: `insertion_time`
      - (enum: yes, no): When the `field` value is one of the following, the `value` is type enum: `is_custom`
      - (array of string): When the `field` value is one of the following, the `value` is an array of strings: `labels`
    - (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
- `Standard` (object)
  - `controls_count` (integer): Number of associated controls
  - `controls_ids` (array of string): List of associated control IDs
  - `created_by` (string): User who created the standard
  - `description` (string): Description of the standard
  - `id` (string): Standard ID
  - `insertion_time` (integer int64): Creation timestamp (epoch)
  - `is_custom` (boolean): Whether this is a custom standard
  - `labels` (array of string): List of labels for categorization
  - `name` (string): Standard name
  - `publisher` (string): Standard publisher/organization
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

## Get single standard by ID (v1)

[only XSIAM]

> Retrieve details of the compliance standard specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Retrieve details of the compliance standard specified by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Retrieve details of the compliance standard specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Standards`

**POST** `/public_api/v1/compliance/get_standard` (getStandard)
Request body (application/json, required):
- `request_data` (object)
  - `id` (string, required): Compliance standard ID
Responses:
- 200: Successfully retrieved standard
  - `standard` (`Standard`)
- 400: Bad request - invalid input parameters
  - `Error`
- 404: Resource not found
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `Standard` (object)
  - `controls_count` (integer): Number of associated controls
  - `controls_ids` (array of string): List of associated control IDs
  - `created_by` (string): User who created the standard
  - `description` (string): Description of the standard
  - `id` (string): Standard ID
  - `insertion_time` (integer int64): Creation timestamp (epoch)
  - `is_custom` (boolean): Whether this is a custom standard
  - `labels` (array of string): List of labels for categorization
  - `name` (string): Standard name
  - `publisher` (string): Standard publisher/organization
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

## Add new standard (v1)

[only XSIAM]

> Create a new compliance standard.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Create a new compliance standard.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Create a new compliance standard.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Standards`

**POST** `/public_api/v1/compliance/add_standard` (addStandard)
Request body (application/json, required):
- `request_data` (object)
  - `controls_ids` (array of string): List of control IDs to associate with this standard. Only custom controls can be included.
  - `description` (string): Description of the standard
  - `labels` (array of string): List of labels for categorization
  - `standard_name` (string, required): Name of the compliance standard
Responses:
- 200: Standard added successfully
  - `SuccessResponse`
- 400: Bad request - invalid input parameters
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `SuccessResponse` (object)
  - `success` (boolean): Operation success status
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

## Edit existing standard (v1)

[only XSIAM]

> Edit an existing compliance standard specified by its ID. \
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Edit an existing compliance standard specified by its ID. \
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Edit an existing compliance standard specified by its ID. \
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Standards`

**POST** `/public_api/v1/compliance/edit_standard` (editStandard)
Request body (application/json, required):
- `request_data` (object)
  - `controls_ids` (array of string): List of control IDs to associate with this standard. Only custom controls can be included.
  - `description` (string): Description of the standard
  - `id` (string, required): Compliance standard ID
  - `labels` (array of string): List of labels for categorization
  - `standard_name` (string): Name of the standard
Responses:
- 200: Standard updated successfully
  - `SuccessResponse`
- 400: Bad request - invalid input parameters
  - `Error`
- 404: Resource not found
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `SuccessResponse` (object)
  - `success` (boolean): Operation success status
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

## Delete standard (v1)

[only XSIAM]

> Delete a the compliance standard specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Delete a the compliance standard specified by its ID.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Delete a the compliance standard specified by its ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Standards`

**POST** `/public_api/v1/compliance/delete_standard` (deleteStandard)
Request body (application/json, required):
- `request_data` (object)
  - `id` (string, required): Compliance standard ID
Responses:
- 200: Standard deleted successfully
  - `SuccessResponse`
- 400: Bad request - invalid input parameters
  - `Error`
- 404: Resource not found
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `SuccessResponse` (object)
  - `success` (boolean): Operation success status
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
