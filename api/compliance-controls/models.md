# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/compliance-controls/models, xdr-api/compliance-controls/models, cortex-cloud-api/compliance-controls/models

## The PapiPaginatedResponse object

Schemas:
- `PapiPaginatedResponse` (object): PAPI pagination envelope
  - PAPI pagination envelope
  - `next_offset` (integer): Offset for the next page, or null if no more results
  - `results` (array of object, required): Array of result items for the current page
  - `total_count` (integer, required): Total number of items matching the query

## The CloneStandardRequest object

Schemas:
- `CloneStandardRequest` (object): Request body for cloning a compliance standard.
  - Request body for cloning a compliance standard.
  - `description` (string): Description for the cloned standard. If empty or omitted, the cloned standard's description will be empty.
  - `name` (string, required): Name for the cloned standard (required).

## The CloneStandardControlResponse object

Schemas:
- `CloneStandardControlResponse` (object): Control representation in the clone standard response.
  - Control representation in the clone standard response.
  - `category_id` (string)
  - `description` (string)
  - `id` (string): New control UUID.
  - `index` (string)
  - `name` (string)
  - `rule_ids` (array of string): Rule IDs associated with this control.
  - `severity` (string)

## The CloneStandardSubcategoryResponse object

Schemas:
- `CloneStandardControlResponse` (object): Control representation in the clone standard response.
  - Control representation in the clone standard response.
  - `category_id` (string)
  - `description` (string)
  - `id` (string): New control UUID.
  - `index` (string)
  - `name` (string)
  - `rule_ids` (array of string): Rule IDs associated with this control.
  - `severity` (string)
- `CloneStandardSubcategoryResponse` (object): Subcategory representation in the clone standard response.
  - Subcategory representation in the clone standard response.
  - `controls` (array of `CloneStandardControlResponse`)
  - `description` (string)
  - `id` (string): New subcategory UUID.
  - `name` (string)
  - `parent_category_id` (string)

## The CloneStandardCategoryResponse object

Schemas:
- `CloneStandardCategoryResponse` (object): Category representation in the clone standard response.
  - Category representation in the clone standard response.
  - `controls` (array of `CloneStandardControlResponse`)
  - `description` (string)
  - `id` (string): New category UUID.
  - `name` (string)
  - `parent_category_id` (string)
  - `subcategories` (array of `CloneStandardSubcategoryResponse`)
- `CloneStandardControlResponse` (object): Control representation in the clone standard response.
  - Control representation in the clone standard response.
  - `category_id` (string)
  - `description` (string)
  - `id` (string): New control UUID.
  - `index` (string)
  - `name` (string)
  - `rule_ids` (array of string): Rule IDs associated with this control.
  - `severity` (string)
- `CloneStandardSubcategoryResponse` (object): Subcategory representation in the clone standard response.
  - Subcategory representation in the clone standard response.
  - `controls` (array of `CloneStandardControlResponse`)
  - `description` (string)
  - `id` (string): New subcategory UUID.
  - `name` (string)
  - `parent_category_id` (string)

## The CloneStandardResponse object

Schemas:
- `CloneStandardCategoryResponse` (object): Category representation in the clone standard response.
  - Category representation in the clone standard response.
  - `controls` (array of `CloneStandardControlResponse`)
  - `description` (string)
  - `id` (string): New category UUID.
  - `name` (string)
  - `parent_category_id` (string)
  - `subcategories` (array of `CloneStandardSubcategoryResponse`)
- `CloneStandardControlResponse` (object): Control representation in the clone standard response.
  - Control representation in the clone standard response.
  - `category_id` (string)
  - `description` (string)
  - `id` (string): New control UUID.
  - `index` (string)
  - `name` (string)
  - `rule_ids` (array of string): Rule IDs associated with this control.
  - `severity` (string)
- `CloneStandardResponse` (object): Response model for a cloned compliance standard with full hierarchy. Returns the newly created standard with all its deep-copied categories, subcategories, controls, and rule associations.
  - Response model for a cloned compliance standard with full hierarchy. Returns the newly created standard with all its deep-copied categories, subcategories, controls, and rule associations.
  - `categories` (array of `CloneStandardCategoryResponse`): Full hierarchy of deep-copied categories with subcategories and controls.
  - `created_by` (string, required)
  - `description` (string): Description of the cloned standard.
  - `id` (string, required): New standard UUID.
  - `insert_ts` (integer int64, required)
  - `is_custom` (boolean, required): Always true for cloned standards.
  - `labels` (array of string): Labels copied from the source standard.
  - `modified_by` (string)
  - `modify_ts` (integer int64)
  - `name` (string, required): Name of the cloned standard.
  - `publisher` (string)
  - `release_date` (string): Always null for cloned standards.
  - `revision` (integer int64, required)
  - `version` (string): Always null for cloned standards.
- `CloneStandardSubcategoryResponse` (object): Subcategory representation in the clone standard response.
  - Subcategory representation in the clone standard response.
  - `controls` (array of `CloneStandardControlResponse`)
  - `description` (string)
  - `id` (string): New subcategory UUID.
  - `name` (string)
  - `parent_category_id` (string)

## The PapiStandardResponse object

Schemas:
- `PapiStandardResponse` (object): PAPI response model for a compliance standard. Fields match be3 PAPI v1 `Standard` schema (snake_case naming).
  - PAPI response model for a compliance standard. Fields match be3 PAPI v1 `Standard` schema (snake_case naming).
  - `created_by` (string, required): User who created the standard
  - `description` (string): Standard description
  - `id` (string, required): Standard unique identifier
  - `insert_ts` (integer int64, required): Creation timestamp (epoch milliseconds)
  - `is_custom` (boolean, required): Whether this is a custom standard
  - `labels` (array of string): List of labels for categorization
  - `modify_ts` (integer int64): Last modification timestamp (epoch milliseconds)
  - `name` (string, required): Standard name
  - `publisher` (string): Standard publisher/organization
  - `release_date` (string): Release date
  - `revision` (integer int64, required): Content-addressable revision hash (signed 64-bit integer)
  - `version` (string): Standard version string

## The PapiStandardCreate object

Schemas:
- `PapiStandardCreate` (object): PAPI request body for creating a standard.
  - PAPI request body for creating a standard.
  - `description` (string, maxLength 2048, default ``): Standard description
  - `labels` (array of string, maxItems 20, items minLength 1, items maxLength 64): Optional labels (max 20 items, each max 64 chars)
  - `name` (string, required, minLength 1, maxLength 256): Standard name (unique per tenant)
  - `publisher` (string): Standard publisher/organization
  - `release_date` (string, default ``): Release date string
  - `version` (string, default `1.0`): Standard version string

## The PapiStandardUpdate object

Schemas:
- `PapiStandardUpdate` (object): PAPI request body for updating a standard. All fields are optional; only included fields are updated.
  - PAPI request body for updating a standard. All fields are optional; only included fields are updated.
  - `description` (string, maxLength 2048): Updated description
  - `labels` (array of string, maxItems 20, items minLength 1, items maxLength 64): Replaces the entire labels array
  - `name` (string, minLength 1, maxLength 256): Updated name (must remain unique per tenant)
  - `publisher` (string): Updated publisher/organization
  - `version` (string): Updated version string

## The PapiCategoryResponse object

Schemas:
- `PapiCategoryResponse` (object): PAPI response model for a compliance category.
  - PAPI response model for a compliance category.
  - `created_at` (integer, required): Creation timestamp (epoch seconds)
  - `created_by` (string, required): User who created the resource
  - `description` (string, maxLength 2048): Optional description
  - `id` (string uuid, required): System-generated UUID v4
  - `modified_at` (integer): Last modification timestamp (epoch seconds)
  - `modified_by` (string): User who last modified the resource
  - `name` (string, required, minLength 1, maxLength 256): Category name
  - `parent_category_id` (string uuid): UUID of the parent category (null for top-level categories)
  - `standard_id` (string uuid, required): UUID of the parent standard

## The PapiCategoryCreate object

Schemas:
- `PapiCategoryCreate` (object): PAPI request body for creating a category.
  - PAPI request body for creating a category.
  - `description` (string, maxLength 2048): Optional description
  - `name` (string, required, minLength 1, maxLength 256): Category name
  - `parent_category_id` (string uuid): Set to a top-level category UUID to create a subcategory. Set to `null` or omit to create a top-level category.
  - `standard_id` (string uuid, required): UUID of the parent standard

## The PapiCategoryUpdate object

Schemas:
- `PapiCategoryUpdate` (object): PAPI request body for updating a category. Only `name` and `description` can be updated; `parent_category_id` is immutable.
  - PAPI request body for updating a category. Only `name` and `description` can be updated; `parent_category_id` is immutable.
  - `description` (string, maxLength 2048): Updated description
  - `name` (string, minLength 1, maxLength 256): Updated category name

## The PapiControlResponse object

Schemas:
- `PapiControlResponse` (object): PAPI response model for a compliance control. Matches `PapiControlResponse` Pydantic model (snake_case v2 naming).
  - PAPI response model for a compliance control. Matches `PapiControlResponse` Pydantic model (snake_case v2 naming).
  - `audit_procedure` (string): Audit procedure
  - `automation_status` (string): Automation status
  - `category_id` (string): UUID of the category or subcategory this control belongs to (null if uncategorized)
  - `created_by` (string, required): User who created the control
  - `description` (string, required): Control description
  - `id` (string, required): Control unique identifier
  - `impact` (string): Impact description
  - `index` (string, required): Control index/number within the standard
  - `insert_ts` (integer int64, required): Creation timestamp (epoch milliseconds)
  - `is_custom` (boolean, required): Whether this is a custom (user-created) control
  - `mitigation` (string): Mitigation guidance
  - `modified_by` (string): User who last modified the control
  - `modify_ts` (integer int64): Last modification timestamp (epoch milliseconds)
  - `name` (string, required): Control name
  - `revision` (integer int64, required): Content-addressable revision hash (signed 64-bit integer)
  - `rule_ids` (array of string): List of rule IDs associated with this control
  - `severity` (string): Control severity level
  - `standard_id` (string, required): UUID of the parent standard this control belongs to

## The PapiControlCreate object

Schemas:
- `PapiControlCreate` (object): PAPI request body for creating a single control. Matches `PapiCreateControlRequest` Pydantic model.
  - PAPI request body for creating a single control. Matches `PapiCreateControlRequest` Pydantic model.
  - `audit_procedure` (string): Audit procedure
  - `automation_status` (string): Automation status (e.g., "automated", "manual")
  - `category_id` (string uuid, required): UUID of the parent category or subcategory (required)
  - `description` (string, maxLength 2048, default ``): Control description
  - `impact` (string): Impact description
  - `index` (string, default ``): Control index/number within the standard (e.g., "1.1", "4.2")
  - `mitigation` (string): Mitigation guidance
  - `name` (string, required, minLength 1, maxLength 256): Control name
  - `rule_ids` (array of string): Optional list of rule IDs to associate with this control
  - `standard_id` (string uuid, required): UUID of the parent standard

## The PapiControlUpdate object

Schemas:
- `PapiControlUpdate` (object): PAPI request body for updating a single control. Matches `PapiUpdateControlRequest` Pydantic model. All fields are optional; only included fields are updated.
  - PAPI request body for updating a single control. Matches `PapiUpdateControlRequest` Pydantic model. All fields are optional; only included fields are updated.
  - `audit_procedure` (string): Updated audit procedure
  - `automation_status` (string): Updated automation status
  - `category_id` (string uuid): Updated category or subcategory ID
  - `description` (string, maxLength 2048): Updated description
  - `impact` (string): Updated impact description
  - `mitigation` (string): Updated mitigation guidance
  - `name` (string, minLength 1, maxLength 256): Updated control name
  - `rule_ids` (array of string): Optional list of rule IDs to associate with this control (replaces existing associations)
  - `severity` (string): Updated severity level

## The PapiBulkDeleteControls object

Schemas:
- `PapiBulkDeleteControls` (object): PAPI request body for bulk deleting controls.
  - PAPI request body for bulk deleting controls.
  - `control_ids` (array of string, required): Array of control IDs to delete

## The BulkControlResultItem object

Schemas:
- `BulkControlResultItem` (object): Result for a single item in a bulk control operation.
  - Result for a single item in a bulk control operation.
  - `error` (string): Error message if the operation failed for this control
  - `id` (string, required): Control ID
  - `success` (boolean, required): Whether the operation succeeded for this control

## The BulkControlResult object

Schemas:
- `BulkControlResult` (object): Aggregated result of a bulk control operation (create, update, or delete). Contains two arrays: `succeeded` lists controls that were processed successfully, and `failed` lists controls that encountered errors.
  - Aggregated result of a bulk control operation (create, update, or delete). Contains two arrays: `succeeded` lists controls that were processed successfully, and `failed` lists controls that encountered errors.
  - `failed` (array of `BulkControlResultItem`, required): Controls that failed processing (each includes an `error` message)
  - `succeeded` (array of `BulkControlResultItem`, required): Controls that were successfully processed
- `BulkControlResultItem` (object): Result for a single item in a bulk control operation.
  - Result for a single item in a bulk control operation.
  - `error` (string): Error message if the operation failed for this control
  - `id` (string, required): Control ID
  - `success` (boolean, required): Whether the operation succeeded for this control

## The BulkUpdateControlItem object

Schemas:
- `BulkUpdateControlItem` (object): Single item in a bulk update controls request. Must include `control_id` to identify the control to update. All other fields are optional; only included fields are updated.
  - Single item in a bulk update controls request. Must include `control_id` to identify the control to update. All other fields are optional; only included fields are updated.
  - `audit_procedure` (string): Updated audit procedure
  - `automation_status` (string): Updated automation status
  - `category_id` (string uuid): Updated category or subcategory ID
  - `control_id` (string, required): UUID of the control to update
  - `description` (string, maxLength 2048): Updated description
  - `impact` (string): Updated impact description
  - `mitigation` (string): Updated mitigation guidance
  - `name` (string, minLength 1, maxLength 256): Updated control name
  - `rule_ids` (array of string): Optional list of rule IDs to associate with this control (replaces existing associations)
  - `severity` (string): Updated severity level

[only XDR]

## The WebControlInHierarchy object

Schemas:
- `WebControlInHierarchy` (object): Lightweight control representation for Web API hierarchy requests/responses.
  - Lightweight control representation for Web API hierarchy requests/responses.
  - `category_id` (string uuid)
  - `description` (string, maxLength 2048, default ``)
  - `id` (string uuid): Control UUID (present in responses, absent in create requests)
  - `index` (string, default ``)
  - `name` (string, required, minLength 1, maxLength 256)
  - `rule_ids` (array of string): Optional list of rule IDs to associate with this control
  - `severity` (string, enum: critical, high, medium, low, informational)

## The WebSubcategoryInHierarchy object

Schemas:
- `WebControlInHierarchy` (object): Lightweight control representation for Web API hierarchy requests/responses.
  - Lightweight control representation for Web API hierarchy requests/responses.
  - `category_id` (string uuid)
  - `description` (string, maxLength 2048, default ``)
  - `id` (string uuid): Control UUID (present in responses, absent in create requests)
  - `index` (string, default ``)
  - `name` (string, required, minLength 1, maxLength 256)
  - `rule_ids` (array of string): Optional list of rule IDs to associate with this control
  - `severity` (string, enum: critical, high, medium, low, informational)
- `WebSubcategoryInHierarchy` (object): Subcategory with nested controls for Web API hierarchy.
  - Subcategory with nested controls for Web API hierarchy.
  - `controls` (array of `WebControlInHierarchy`)
  - `description` (string, maxLength 2048)
  - `id` (string uuid)
  - `name` (string, required, minLength 1, maxLength 256)
  - `parent_category_id` (string uuid)

## The WebCategoryInHierarchy object

Schemas:
- `WebCategoryInHierarchy` (object): Category with nested controls and subcategories for Web API hierarchy.
  - Category with nested controls and subcategories for Web API hierarchy.
  - `controls` (array of `WebControlInHierarchy`)
  - `description` (string, maxLength 2048)
  - `id` (string uuid)
  - `name` (string, required, minLength 1, maxLength 256)
  - `parent_category_id` (string uuid)
  - `subcategories` (array of `WebSubcategoryInHierarchy`)
- `WebControlInHierarchy` (object): Lightweight control representation for Web API hierarchy requests/responses.
  - Lightweight control representation for Web API hierarchy requests/responses.
  - `category_id` (string uuid)
  - `description` (string, maxLength 2048, default ``)
  - `id` (string uuid): Control UUID (present in responses, absent in create requests)
  - `index` (string, default ``)
  - `name` (string, required, minLength 1, maxLength 256)
  - `rule_ids` (array of string): Optional list of rule IDs to associate with this control
  - `severity` (string, enum: critical, high, medium, low, informational)
- `WebSubcategoryInHierarchy` (object): Subcategory with nested controls for Web API hierarchy.
  - Subcategory with nested controls for Web API hierarchy.
  - `controls` (array of `WebControlInHierarchy`)
  - `description` (string, maxLength 2048)
  - `id` (string uuid)
  - `name` (string, required, minLength 1, maxLength 256)
  - `parent_category_id` (string uuid)

## The WebControlMetadataResponse object

Schemas:
- `WebControlMetadataResponse` (object): Lightweight control representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - Lightweight control representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - `id` (string uuid, required): Control unique identifier
  - `name` (string, required): Control name
  - `rule_ids` (array of string, required): List of rule IDs associated with this control

## The WebSubcategoryMetadataResponse object

Schemas:
- `WebControlMetadataResponse` (object): Lightweight control representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - Lightweight control representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - `id` (string uuid, required): Control unique identifier
  - `name` (string, required): Control name
  - `rule_ids` (array of string, required): List of rule IDs associated with this control
- `WebSubcategoryMetadataResponse` (object): Lightweight subcategory representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - Lightweight subcategory representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - `controls` (array of `WebControlMetadataResponse`, required): Controls within this subcategory
  - `id` (string uuid, required): Subcategory unique identifier
  - `name` (string, required): Subcategory name
  - `parent_category_id` (string uuid, required): UUID of the parent category

## The WebCategoryMetadataResponse object

Schemas:
- `WebCategoryMetadataResponse` (object): Lightweight category representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - Lightweight category representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - `controls` (array of `WebControlMetadataResponse`, required): Controls directly under this category
  - `id` (string uuid, required): Category unique identifier
  - `name` (string, required): Category name
  - `parent_category_id` (string uuid, required): Always null for top-level categories
  - `subcategories` (array of `WebSubcategoryMetadataResponse`, required): Subcategories within this category
- `WebControlMetadataResponse` (object): Lightweight control representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - Lightweight control representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - `id` (string uuid, required): Control unique identifier
  - `name` (string, required): Control name
  - `rule_ids` (array of string, required): List of rule IDs associated with this control
- `WebSubcategoryMetadataResponse` (object): Lightweight subcategory representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - Lightweight subcategory representation with only essential fields. Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
  - `controls` (array of `WebControlMetadataResponse`, required): Controls within this subcategory
  - `id` (string uuid, required): Subcategory unique identifier
  - `name` (string, required): Subcategory name
  - `parent_category_id` (string uuid, required): UUID of the parent category

[/only]

## The ErrorResponse object

Schemas:
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong

## The ImportJobResponse object

Schemas:
- `ImportJobResponse` (object)
  - `created_at` (string date-time, required)
  - `job_id` (string uuid, required)
  - `status` (string, required, enum: pending)

## The ImportStandardResult object

Schemas:
- `ImportStandardResult` (object)
  - `categories_created` (integer)
  - `controls_created` (integer)
  - `error` (object)
    - `code` (string)
    - `message` (string)
  - `folder` (string, required)
  - `standard_id` (string uuid)
  - `standard_name` (string, required)
  - `status` (string, required, enum: success, failed)

## The ImportStatusResponse object

Schemas:
- `ImportStandardResult` (object)
  - `categories_created` (integer)
  - `controls_created` (integer)
  - `error` (object)
    - `code` (string)
    - `message` (string)
  - `folder` (string, required)
  - `standard_id` (string uuid)
  - `standard_name` (string, required)
  - `status` (string, required, enum: success, failed)
- `ImportStatusResponse` (object)
  - `completed_at` (string date-time)
  - `created_at` (string date-time, required)
  - `job_id` (string uuid, required)
  - `processed_standards` (integer)
  - `results` (array of `ImportStandardResult`)
  - `status` (string, required, enum: pending, processing, completed, failed)
  - `total_standards` (integer)

## The ExportRequest object

Schemas:
- `ExportRequest` (object)
  - `standard_ids` (array of string uuid)

## The ExportJobResponse object

Schemas:
- `ExportJobResponse` (object)
  - `created_at` (string date-time, required)
  - `job_id` (string uuid, required)
  - `status` (string, required, enum: pending)

## The ExportStatusResponse object

Schemas:
- `ExportStatusResponse` (object)
  - `completed_at` (string date-time)
  - `created_at` (string date-time, required)
  - `download_url` (string)
  - `job_id` (string uuid, required)
  - `processed_standards` (integer)
  - `status` (string, required, enum: pending, processing, completed, failed)
  - `total_standards` (integer)

[only XDR]

## The FilterParams object

Schemas:
- `FilterParams` (object)
  - `ENUM_VALUES` (array of object)
    - `NAME` (string)
    - `PRETTY_NAME` (string)
  - `EXPAND_TREE_ON_SEARCH` (boolean, default `false`)
  - `HIGHLIGHT_TYPEAHEAD` (boolean, default `false`)
  - `IS_COUNTABLE` (boolean, default `false`)
  - `WILDCARD_FILTERABLE` (boolean, default `false`)

## The ColumnDefinition object

Schemas:
- `ColumnDefinition` (object)
  - `COLUMN_TYPE` (string, default `DEFAULT`, enum: DEFAULT)
  - `DATA_TYPE` (string, enum: TEXT, TIMESTAMP, ENUM, ARRAY, JSON)
  - `FIELD_NAME` (string): Lowercase field name matching the key in get_data DATA rows
  - `FIELD_PRETTY_NAME` (string): Human-readable column header
  - `FILTERABLE` (boolean, default `false`)
  - `FILTER_PARAMS` (`FilterParams`)
  - `IS_HIDDEN` (boolean, default `false`)
  - `ORDER_POSITION` (integer, default `0`)
  - `SORTABLE` (boolean, default `false`)
- `FilterParams` (object)
  - `ENUM_VALUES` (array of object)
    - `NAME` (string)
    - `PRETTY_NAME` (string)
  - `EXPAND_TREE_ON_SEARCH` (boolean, default `false`)
  - `HIGHLIGHT_TYPEAHEAD` (boolean, default `false`)
  - `IS_COUNTABLE` (boolean, default `false`)
  - `WILDCARD_FILTERABLE` (boolean, default `false`)

## The PredefinedFilter object

Schemas:
- `PredefinedFilter` (object)
  - `filter` ()
  - `sort` (array of )

## The SortObject object

Schemas:
- `SortObject` (object)
  - `FIELD` (string, required): Field name to sort by (matches FIELD_NAME in ColumnDefinition)
  - `ORDER` (string, required, enum: ASC, DESC)

## The Paging object

Schemas:
- `Paging` (object)
  - `from` (integer, required, minimum 0): Zero-based start index
  - `to` (integer, required, minimum 0): Exclusive end index (to - from = page size)

## The FilterData object

Schemas:
- `FilterData` (object)
  - `filter` (): Predicate filter object (AND/OR tree of Filter conditions)
  - `free_text` (string, default ``)
  - `locked` (object): Locked (non-user-removable) filter predicates. Optional. For `COMPLIANCE_CONTROLS`, a legacy way to scope to a standard is an `AND` array with a `SEARCH_FIELD: "STANDARDS"` predicate (`SEARCH_TYPE: "ARRAY_CONTAINS"`) whose `SEARCH_VALUE` is the standard name. This is **not required** — the preferred approach is a `standard_name` predicate in `filter_data.filter`. If neither is supplied, all controls are returned.
  - `paging` (`Paging`)
  - `sort` (array of `SortObject`, default `[]`)
  - `visible_columns` (array of string)
- `Paging` (object)
  - `from` (integer, required, minimum 0): Zero-based start index
  - `to` (integer, required, minimum 0): Exclusive end index (to - from = page size)
- `SortObject` (object)
  - `FIELD` (string, required): Field name to sort by (matches FIELD_NAME in ColumnDefinition)
  - `ORDER` (string, required, enum: ASC, DESC)

## The ViewDataReply object

Schemas:
- `ViewDataReply` (object)
  - `DATA` (array of object, required): List of row objects. Field names are lowercase and match the `FIELD_NAME` values returned by `GET /get_view_def`.
  - `FILTER_COUNT` (integer, required): Number of records matching the current filter/page
  - `TOTAL_COUNT` (integer, required): Total number of records in the table (unfiltered)

## The S2SRuleItem object

Schemas:
- `S2SRuleItem` (object): A single rule to associate with a control. Accepts BOTH be3 rule-payload spellings (CRTX-265311): * canonical: `rule_id` / `rule_type` (single-control public-API path, migration/content-sync models, and the persisted contract). * controls-catalog rule-management / bulk path: `_logic_id` (aliased to `rule_id`) and `type` (aliased to `rule_type`). That path forwards raw rule objects that also carry display fields (`name`, `description`, `severity`, `_scannable_assets`, `_generate_*`); those extra fields are IGNORED, not rejected. The persisted contract is UNCHANGED — the compliance_control_rules PK is `(control_id, control_revision, rule_id, rule_type)`; only the accepted INPUT keys are widened.
  - A single rule to associate with a control. Accepts BOTH be3 rule-payload spellings (CRTX-265311): * canonical: `rule_id` / `rule_type` (single-control public-API path, migration/content-sync models, and the persisted contract). * controls-catalog rule-management / bulk path: `_logic_id` (aliased to `rule_id`) and `type` (aliased to `rule_type`). That path forwards raw rule objects that also carry display fields (`name`, `description`, `severity`, `_scannable_assets`, `_generate_*`); those extra fields are IGNORED, not rejected. The persisted contract is UNCHANGED — the compliance_control_rules PK is `(control_id, control_revision, rule_id, rule_type)`; only the accepted INPUT keys are widened.
  - `_logic_id` (string): be3 rule-management alias for `rule_id`. Either `rule_id` or `_logic_id` must be present.
  - `rule_id` (string, required): Identifier of the rule to associate. Accepts either `rule_id` or the be3 `_logic_id` alias.
  - `rule_type` (string, default `custom`): Type of the rule (e.g. 'custom', 'ootb'). Accepts either `rule_type` or the be3 `type` alias. Defaults to 'custom'.
  - `type` (string): be3 rule-management alias for `rule_type`.

## The RuleWithType object

Schemas:
- `RuleWithType` (object): A single rule entry with its type, name, and severity.
  - A single rule entry with its type, name, and severity.
  - `rule_id` (string, required): Identifier of the rule.
  - `rule_name` (string, required): Display name of the rule (empty until enriched from rule service).
  - `rule_severity` (string, required): Severity of the rule (empty until enriched from rule service).
  - `rule_type` (string, required): Type of the rule (e.g. 'config', 'custom', 'ootb').

## The S2SSearchCondition object

Schemas:
- `S2SSearchCondition` (object): A single filter condition for the standards search endpoint.
  - A single filter condition for the standards search endpoint.
  - `field` (string, required): Field name to filter on (e.g. 'name', 'is_custom', 'labels').
  - `operator` (string, default `eq`): Comparison operator (e.g. 'eq', 'contains', 'in').
  - `value` (required): Value to compare against.

## The S2SSearchSort object

Schemas:
- `S2SSearchSort` (object): Sort specification for the standards search endpoint.
  - Sort specification for the standards search endpoint.
  - `field` (string, required): Field name to sort by.
  - `order` (string, default `desc`, enum: asc, desc): Sort direction: 'asc' or 'desc'.

## The S2SSearchPaging object

Schemas:
- `S2SSearchPaging` (object): Pagination specification for the standards search endpoint.
  - Pagination specification for the standards search endpoint.
  - `limit` (integer, minimum 1, maximum 200, default `50`): Maximum number of results to return.
  - `offset` (integer, minimum 0, default `0`): Number of results to skip.

## The S2SSearchFilterData object

Schemas:
- `S2SSearchCondition` (object): A single filter condition for the standards search endpoint.
  - A single filter condition for the standards search endpoint.
  - `field` (string, required): Field name to filter on (e.g. 'name', 'is_custom', 'labels').
  - `operator` (string, default `eq`): Comparison operator (e.g. 'eq', 'contains', 'in').
  - `value` (required): Value to compare against.
- `S2SSearchFilterData` (object): Filter data envelope for the standards search endpoint.
  - Filter data envelope for the standards search endpoint.
  - `conditions` (array of `S2SSearchCondition`, default `[]`)
  - `paging` (`S2SSearchPaging`)
  - `sort` (array of `S2SSearchSort`, default `[]`)
- `S2SSearchPaging` (object): Pagination specification for the standards search endpoint.
  - Pagination specification for the standards search endpoint.
  - `limit` (integer, minimum 1, maximum 200, default `50`): Maximum number of results to return.
  - `offset` (integer, minimum 0, default `0`): Number of results to skip.
- `S2SSearchSort` (object): Sort specification for the standards search endpoint.
  - Sort specification for the standards search endpoint.
  - `field` (string, required): Field name to sort by.
  - `order` (string, default `desc`, enum: asc, desc): Sort direction: 'asc' or 'desc'.

## The S2SStandardsMetadataFilterData object

Schemas:
- `S2SSearchCondition` (object): A single filter condition for the standards search endpoint.
  - A single filter condition for the standards search endpoint.
  - `field` (string, required): Field name to filter on (e.g. 'name', 'is_custom', 'labels').
  - `operator` (string, default `eq`): Comparison operator (e.g. 'eq', 'contains', 'in').
  - `value` (required): Value to compare against.
- `S2SSearchPaging` (object): Pagination specification for the standards search endpoint.
  - Pagination specification for the standards search endpoint.
  - `limit` (integer, minimum 1, maximum 200, default `50`): Maximum number of results to return.
  - `offset` (integer, minimum 0, default `0`): Number of results to skip.
- `S2SSearchSort` (object): Sort specification for the standards search endpoint.
  - Sort specification for the standards search endpoint.
  - `field` (string, required): Field name to sort by.
  - `order` (string, default `desc`, enum: asc, desc): Sort direction: 'asc' or 'desc'.
- `S2SStandardsMetadataFilterData` (object): Filter data envelope for the S2S compliance metadata endpoint. Mirrors the be3 `filter_data` shape used by sibling search endpoints but scoped to the small set of metadata filters: `standard_ids`, `control_ids`, `rule_ids`, `is_custom`. Filter conditions are expressed via the `conditions` array of `S2SSearchCondition` (field/operator/value triplets). Multiple conditions are combined with AND semantics; multiple conditions on the same field are intersected.
  - Filter data envelope for the S2S compliance metadata endpoint. Mirrors the be3 `filter_data` shape used by sibling search endpoints but scoped to the small set of metadata filters: `standard_ids`, `control_ids`, `rule_ids`, `is_custom`. Filter conditions are expressed via the `conditions` array of `S2SSearchCondition` (field/operator/value triplets). Multiple conditions are combined with AND semantics; multiple conditions on the same field are intersected.
  - `conditions` (array of `S2SSearchCondition`): List of filter conditions. Supported `field` values: - `standard_ids` / `control_ids` / `rule_ids` (operator `in`/`eq`, value: list of strings) - `is_custom` (operator `eq`, value: bool)
  - `paging` (`S2SSearchPaging`)
  - `sort` (array of `S2SSearchSort`): Sort specifications (currently informational; result order is service-defined).

## The ContentSyncStandard object

Schemas:
- `ContentSyncStandard` (object): A single standard in the content sync payload.
  - A single standard in the content sync payload.
  - `control_ids` (array of string, default `[]`): List of control UUIDs belonging to this standard.
  - `description` (string, default ``): Description of the standard.
  - `id` (string, required): UUID of the standard.
  - `is_custom` (boolean, default `false`): Whether this is a custom standard.
  - `labels` (array of string, default `[]`): Labels for the standard.
  - `name` (string, required): Name of the standard.
  - `publisher` (string): Publisher of the standard.
  - `release_date` (string, required): Release date of the standard.
  - `revision` (integer int64, required): Content-addressable revision hash.
  - `status` (string, default `ACTIVE`): Status: ACTIVE or INACTIVE.
  - `version` (string, required): Version string.

## The ContentSyncControl object

Schemas:
- `ContentSyncControl` (object): A single control in the content sync payload.
  - A single control in the content sync payload.
  - `audit_procedure` (string)
  - `automation_status` (string)
  - `category` (string): Category name string (mapped to category entity in Postgres).
  - `description` (string, default ``): Description of the control.
  - `id` (string, required): UUID of the control.
  - `impact` (string)
  - `index` (string, required): Index of the control within its standard.
  - `is_custom` (boolean, default `false`): Whether this is a custom control.
  - `mitigation` (string)
  - `name` (string, required): Name of the control.
  - `revision` (integer int64, required): Content-addressable revision hash.
  - `severity` (string): Severity level.
  - `status` (string, default `ACTIVE`): Status: ACTIVE or INACTIVE.
  - `sub_category` (string): Sub-category name string (mapped to child category entity).

## The ContentSyncStandardToControlRelation object

Schemas:
- `ContentSyncStandardToControlRelation` (object): A standard-to-control relation.
  - A standard-to-control relation.
  - `control_id` (string, required): UUID of the control.
  - `revision` (integer int64, required): Revision hash for this relation.
  - `standard_id` (string, required): UUID of the standard.

## The ContentSyncControlToRuleRelation object

Schemas:
- `ContentSyncControlToRuleRelation` (object): A control-to-rule relation.
  - A control-to-rule relation.
  - `asset_type_id` (string): Asset type ID for the rule.
  - `control_id` (string, required): UUID of the control.
  - `logic_id` (string): Logic ID for the rule.
  - `rule_id` (string, required): ID of the rule.

## The CatalogDataRow object

Schemas:
- `CatalogDataRow` (object): A single row of catalog data for the assessment calc job.
  - A single row of catalog data for the assessment calc job.
  - `control_category` (string)
  - `control_id` (string, required): UUID of the control.
  - `control_index` (string, required): Index of the control.
  - `control_is_custom` (boolean, default `false`)
  - `control_name` (string, required): Name of the control.
  - `control_revision` (integer int64, required): Revision of the control.
  - `control_severity` (string)
  - `control_sub_category` (string)
  - `standard_id` (string, required): UUID of the standard.
  - `standard_labels` (array of string, default `[]`)
  - `standard_name` (string, required): Name of the standard.
  - `standard_revision` (integer int64, required): Revision of the standard.

[/only]

## The GetAssessmentProfilesRequest object

Schemas:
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
- `GetAssessmentProfilesRequest` (object)
  - `request_data` (object, required)
    - `filters` (array of `AssessmentProfileFilter`)
    - `search_from` (integer, minimum 0, default `0`): Zero-based index of the first assessment profile to return. Use with `search_to` to page through results. For example, `search_from: 0` starts at the first assessment profile; `search_from: 50` skips the first 50.
    - `search_to` (integer, minimum 1, default `100`): Zero-based index marking the end of the page (exclusive). The response includes assessment profiles from `search_from` up to, but not including, `search_to`. For example, `search_from: 0` and `search_to: 50` returns the first 50 assessment profiles.
    - `sort` (`AssessmentProfileSortObject`)

## The EditAssessmentProfileRequest object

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

## The AssessmentProfileFilter object

Schemas:
- `AssessmentProfileFilter` (object)
  - `field` (string): Identifies the assessment profile field the filter should match. Filters are based on the following keywords: - `name`: Assessment profile name - `standard_name` : Standard name - `description`: Assessment profile description - `asset_group_name`: Asset Group name - `created_by`: Creator of the assessment profile - `modified_by`: Modifier of the assessment profile - `id`: Assessment profile ID - `report_type`: Report type - `standard_id`: Standard ID - `creation_time`: Assessment profile's creation time - `modification_time`: Assessment profile's modification time - `enabled`: Whether the assessment profile is enabled - `asset_group_id`: Asset Group ID
  - `operator` (string): Identifies the comparison operator you want to use for this filter. Valid keywords are: `eq` / `neq` / `contains` / `not_contains` - `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`: String `gte`, `lte`, `range`, `relative_timestamp` - `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds `in` - `enabled`: valid values are `yes` or `no` `eq` / `neq` - `asset_group_id`: String
  - `value` (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter
    - oneOf:
      - (string): When the `field` value is one of the following, the `value` is type string: `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`, `asset_group_id`
      - (integer): When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`
      - (enum: yes, no): When the `field` value is one of the following, the `value` is type enum: `enabled`
    - (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter

## The AssessmentProfileSortObject object

Schemas:
- `AssessmentProfileSortObject` (object)
  - `field` (string, default `creation_time`, enum: name, category, subcategory, creation_time, created_by, modified_by, modified_ts, id, description, standard_name, standard_id, enabled, asset_group_name, modification_time, report_type): Sort according to this field
  - `keyword` (string, default `asc`, enum: asc, desc): Sort in ascending (`asc`) or descending (`desc`) order

## The AssetSortObject object

Schemas:
- `AssetSortObject` (object)
  - `field` (string, default `asset_name`, enum: asset_name, asset_type, status, rule_name, control_name, severity, rule_type): Field to sort by
  - `keyword` (string, default `asc`, enum: asc, desc): Sort direction

## The AssessmentProfile object

[only XSIAM XDR]

Schemas:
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

## The AssessmentProfilesResponse object

[only XSIAM XDR]

Schemas:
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
- `AssessmentProfilesResponse` (object)
  - `reply` (object)
    - `assessment_profiles` (array of `AssessmentProfile`)
    - `result_count` (integer): Number of records matching the filter + paging
    - `total_count` (integer): Total number of records

[/only]

[only CLOUD]

Schemas:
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
- `AssessmentProfilesResponse` (object)
  - `reply` (object)
    - `assessment_profiles` (array of `AssessmentProfile`)
    - `result_count` (integer): Number of records matching the filter + paging
    - `total_count` (integer): Total number of records

[/only]

## The AssessmentProfileResponse object

[only XSIAM XDR]

Schemas:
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
- `AssessmentProfileResponse` ()
  - `AssessmentProfile`

[/only]

[only CLOUD]

Schemas:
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
- `AssessmentProfileResponse` ()
  - `AssessmentProfile`

[/only]

## The GetAssessmentResultsRequest object

Schemas:
- `AssessmentResultFilterObject` (object): Filter object for querying assessment results
  - Filter object for querying assessment results
  - `field` (string, required, enum: labels): Field to filter on (only 'labels' is supported)
  - `operator` (string, required, enum: contains, not_contains): Filter operator to apply. Valid values include: - `contains` - `not_contains`
  - `value` (string, required): Value to filter by
- `GetAssessmentResultsRequest` (object)
  - `request_data` (object, required)
    - `filters` (array of `AssessmentResultFilterObject`): Array of filter objects

## The AssessmentResultsResponse object

Schemas:
- `AssessmentResult` (object): Individual assessment profile result data
  - (object): Individual assessment profile result data
- `AssessmentResultsResponse` (object)
  - `reply` (object)
    - `data` (array of `AssessmentResult`): Array of assessment profile results
    - `result_count` (integer): Number of assessment results matching the applied filters
    - `standard_filter_count` (integer): Count from standard filter processing
    - `standard_total_count` (integer): Total count from standard processing
    - `total_count` (integer): Total number of assessment results available

## The AssessmentResult object

Schemas:
- `AssessmentResult` (object): Individual assessment profile result data
  - (object): Individual assessment profile result data

## The GetAssetsRequest object

Schemas:
- `AssetFilterObject` (object): Filter object for querying compliance assets
  - allOf:
    - if:
      - `field` (enum: asset_name, rule_name, control_name, rule_type, ASSET_NAME, RULE_NAME, CONTROL_NAME, RULE_TYPE)
    - then:
      - `operator` (enum: eq, neq, contains, not_contains)
    - if:
      - `field` (enum: asset_type, status, severity, ASSET_TYPE, STATUS, SEVERITY)
    - then:
      - `operator` (enum: eq, neq)
    - if:
      - `field` (enum: status, STATUS)
    - then:
      - `value` (enum: Failed, Passed, Not Assessed)
    - if:
      - `field` (enum: severity, SEVERITY)
    - then:
      - `value` (enum: low, medium, high, critical, info, informational)
  - Filter object for querying compliance assets
  - `field` (string, required, enum: asset_name, asset_type, status, rule_name, control_name, severity, rule_type, SEVERITY, ASSET_NAME, ASSET_TYPE, STATUS, RULE_NAME, CONTROL_NAME, RULE_TYPE): Field to filter on
  - `operator` (string, required): Filter operator to apply
  - `value` (string, required): Value to filter by
- `AssetSortObject` (object)
  - `field` (string, default `asset_name`, enum: asset_name, asset_type, status, rule_name, control_name, severity, rule_type): Field to sort by
  - `keyword` (string, default `asc`, enum: asc, desc): Sort direction
- `GetAssetsRequest` (object)
  - `request_data` (object, required)
    - `assessment_profile_revision` (string, required): Assessment profile revision identifier
    - `filters` (array of `AssetFilterObject`): Array of filter objects for filtering assets
    - `last_evaluation_time` (integer int64, required): Last evaluation timestamp in epoch format
    - `search_from` (integer, minimum 0, default `0`): Starting index for pagination
    - `search_to` (integer, minimum 1, default `100`): Ending index for pagination
    - `sort` (`AssetSortObject`)

## The AssetsResponse object

Schemas:
- `AssetsResponse` (object)
  - `reply` (object)
    - `assets` (array of `ComplianceAsset`): Array of compliance assets
    - `filter_count` (integer): Number of assets matching the applied filters
    - `result_count` (integer): Number of assets matching the applied filters + paging
    - `total_count` (integer): Total number of assets available
- `ComplianceAsset` (object): Compliance asset information
  - Compliance asset information
  - `ASSET_ID` (string): Identifier for the asset
  - `ASSET_NAME` (string): Name of the asset
  - `ASSET_STRONG_ID` (string): Strong identifier for the asset
  - `ASSET_TYPE` (string): Type of the asset
  - `CONTROL` (string): Associated compliance control
  - `CONTROL_REVISION_ID` (integer int64): Identifier for the associated compliance control
  - `ORGANIZATION` (string): Organization identifier
  - `PROVIDER` (string): Cloud provider
  - `REALM` (string): Realm identifier
  - `REGION` (string): Geographic region
  - `RULE_NAME` (string): Name of the compliance rule
  - `RULE_REVISION_ID` (string): Identifier for the compliance rule
  - `RULE_TYPE` (string): Type of the compliance rule
  - `SEVERITY` (string, enum: low, medium, high, critical): Severity level of the compliance issue
  - `SOURCE` (string): Asset source
  - `STATUS` (string, enum: FAILED, PASSED, NOT_ASSESSED): Compliance status of the asset
  - `TAGS` (object): Asset tags
    - (any key: string)

## The ComplianceAsset object

Schemas:
- `ComplianceAsset` (object): Compliance asset information
  - Compliance asset information
  - `ASSET_ID` (string): Identifier for the asset
  - `ASSET_NAME` (string): Name of the asset
  - `ASSET_STRONG_ID` (string): Strong identifier for the asset
  - `ASSET_TYPE` (string): Type of the asset
  - `CONTROL` (string): Associated compliance control
  - `CONTROL_REVISION_ID` (integer int64): Identifier for the associated compliance control
  - `ORGANIZATION` (string): Organization identifier
  - `PROVIDER` (string): Cloud provider
  - `REALM` (string): Realm identifier
  - `REGION` (string): Geographic region
  - `RULE_NAME` (string): Name of the compliance rule
  - `RULE_REVISION_ID` (string): Identifier for the compliance rule
  - `RULE_TYPE` (string): Type of the compliance rule
  - `SEVERITY` (string, enum: low, medium, high, critical): Severity level of the compliance issue
  - `SOURCE` (string): Asset source
  - `STATUS` (string, enum: FAILED, PASSED, NOT_ASSESSED): Compliance status of the asset
  - `TAGS` (object): Asset tags
    - (any key: string)

## The AssessmentResultFilterObject object

Schemas:
- `AssessmentResultFilterObject` (object): Filter object for querying assessment results
  - Filter object for querying assessment results
  - `field` (string, required, enum: labels): Field to filter on (only 'labels' is supported)
  - `operator` (string, required, enum: contains, not_contains): Filter operator to apply. Valid values include: - `contains` - `not_contains`
  - `value` (string, required): Value to filter by

## The AssetFilterObject object

Schemas:
- `AssetFilterObject` (object): Filter object for querying compliance assets
  - allOf:
    - if:
      - `field` (enum: asset_name, rule_name, control_name, rule_type, ASSET_NAME, RULE_NAME, CONTROL_NAME, RULE_TYPE)
    - then:
      - `operator` (enum: eq, neq, contains, not_contains)
    - if:
      - `field` (enum: asset_type, status, severity, ASSET_TYPE, STATUS, SEVERITY)
    - then:
      - `operator` (enum: eq, neq)
    - if:
      - `field` (enum: status, STATUS)
    - then:
      - `value` (enum: Failed, Passed, Not Assessed)
    - if:
      - `field` (enum: severity, SEVERITY)
    - then:
      - `value` (enum: low, medium, high, critical, info, informational)
  - Filter object for querying compliance assets
  - `field` (string, required, enum: asset_name, asset_type, status, rule_name, control_name, severity, rule_type, SEVERITY, ASSET_NAME, ASSET_TYPE, STATUS, RULE_NAME, CONTROL_NAME, RULE_TYPE): Field to filter on
  - `operator` (string, required): Filter operator to apply
  - `value` (string, required): Value to filter by

## The Filter object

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

## The Control object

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

[/only]

## The ComplianceReport object

Schemas:
- `ComplianceReport` (object): Archived compliance assessment report
  - Archived compliance assessment report
  - `ASSESSMENT_PROFILE` (string): Assessment profile name
  - `ASSESSMENT_PROFILE_ID` (string): Assessment profile ID
  - `ASSET_GROUP` (string): Asset group name
  - `CONTROLS_STATUS` (array of object): Number of controls per status
    - `count` (integer)
    - `pretty_name` (string)
    - `value` (string)
  - `CSV_FILE_DELETED` (boolean): `true` when the CSV file is no longer available for download (by default, 3 days after the evaluation time)
  - `EVALUATION_TIME` (integer int64): Evaluation time, epoch milliseconds (UTC)
  - `FAILED_CONTROLS_SEVERITY` (array of object): Severity breakdown of failed controls
    - `count` (integer)
    - `pretty_name` (string)
    - `value` (string)
  - `REPORT_ID` (integer): Report ID. Use it as `report_id` in **Generate a download link for a compliance report**.
  - `SCORE` (number): Compliance score
  - `STANDARD_NAME` (string): Compliance standard name

## The ReportFilter object

Schemas:
- `ReportFilter` (object)
  - `field` (required, enum: standard_name, assessment_profile_name, asset_group_name, score, evaluation_time): Identifies the compliance report field the filter should match. Filters are based on the following keywords: - `standard_name`: Standard name - `assessment_profile_name`: Assessment profile name - `asset_group_name`: Asset Group name - `score`: Compliance score - `evaluation_time`: Evaluation time
  - `operator` (required, enum: eq, neq, contains, not_contains, gte, lte, range, relative_timestamp): Identifies the comparison operator you want to use for this filter. Valid keywords are: `eq` / `neq` / `contains` / `not_contains`: - `standard_name`, `assessment_profile_name`, `asset_group_name`: String `gte` / `lte` / `range` / `relative_timestamp`: - `evaluation_time``: Integer in timestamp epoch milliseconds `gte` / `lte` / `eq` / `neq`: - `score`: Integer
  - `value` (required): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
    - oneOf:
      - (string): When the `field` value is one of the following, the `value` is type string: `standard_name`, `assessment_profile_name`, `asset_group_name`
      - (integer): When the `field` value is one of the following, the `value` is type integer: `evaluation_time`, `score`
    - (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.

## The Rule object

Schemas:
- `Rule` (object)
  - `description` (string): Description of the rule
  - `generate_findings` (boolean, required): Whether to generate findings for this rule
  - `generate_issues` (boolean, required): Whether to generate issues for this rule
  - `generate_scan_logs` (boolean, required): Whether to generate scan logs for this rule
  - `logical_id` (string, required): Logical identifier for the rule
  - `name` (string, required): Rule name
  - `remediation_steps` (string): Steps to remediate violations
  - `scannable_assets` (array of string, required): List of scannable asset types
  - `severity` (string, default `low`, enum: low, medium, high, critical): Rule severity level
  - `type` (string, required, enum: Identity, k8s, Kubernetes, VM, Config, Data, CI_CD, CI/CD, AI, ASM, Graph, Saas): Rule type. `k8s` is deprecated; use `Kubernetes`. `CI_CD` is deprecated; use `CI/CD`.

## The Error object

Schemas:
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

## The Findings object

Schemas:
- `Findings` (object)
  - `ids` (array of string)

## The Issues object

Schemas:
- `Issues` (array of object)
  - `ids` (array of string): List of issue IDs with this level of severity
  - `name` (string): Severity name
  - `pretty_name` (string)
  - `value` (integer): The number of issues with this level of severity

## The SuccessResponse object

Schemas:
- `SuccessResponse` (object)
  - `success` (boolean): Operation success status

## The Standard object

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

## The StandardFilter object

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
