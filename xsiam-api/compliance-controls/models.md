# Models

## The PapiPaginatedResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiPaginatedResponse":{"type":"object","description":"PAPI pagination envelope","required":["total_count","results"],"properties":{"total_count":{"type":"integer","description":"Total number of items matching the query"},"results":{"type":"array","items":{"type":"object"},"description":"Array of result items for the current page"},"next_offset":{"type":"integer","nullable":true,"description":"Offset for the next page, or null if no more results"}}}}}}
```

## The CloneStandardRequest object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"CloneStandardRequest":{"type":"object","description":"Request body for cloning a compliance standard.","required":["name"],"properties":{"name":{"type":"string","description":"Name for the cloned standard (required)."},"description":{"type":"string","nullable":true,"description":"Description for the cloned standard. If empty or omitted, the cloned standard's description will be empty."}}}}}}
```

## The CloneStandardControlResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"CloneStandardControlResponse":{"type":"object","description":"Control representation in the clone standard response.","properties":{"id":{"type":"string","description":"New control UUID."},"name":{"type":"string"},"index":{"type":"string"},"description":{"type":"string"},"severity":{"type":"string","nullable":true},"category_id":{"type":"string","nullable":true},"rule_ids":{"type":"array","items":{"type":"string"},"description":"Rule IDs associated with this control."}}}}}}
```

## The CloneStandardSubcategoryResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"CloneStandardSubcategoryResponse":{"type":"object","description":"Subcategory representation in the clone standard response.","properties":{"id":{"type":"string","description":"New subcategory UUID."},"name":{"type":"string"},"description":{"type":"string","nullable":true},"parent_category_id":{"type":"string","nullable":true},"controls":{"type":"array","items":{"$ref":"#/components/schemas/CloneStandardControlResponse"}}}},"CloneStandardControlResponse":{"type":"object","description":"Control representation in the clone standard response.","properties":{"id":{"type":"string","description":"New control UUID."},"name":{"type":"string"},"index":{"type":"string"},"description":{"type":"string"},"severity":{"type":"string","nullable":true},"category_id":{"type":"string","nullable":true},"rule_ids":{"type":"array","items":{"type":"string"},"description":"Rule IDs associated with this control."}}}}}}
```

## The CloneStandardCategoryResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"CloneStandardCategoryResponse":{"type":"object","description":"Category representation in the clone standard response.","properties":{"id":{"type":"string","description":"New category UUID."},"name":{"type":"string"},"description":{"type":"string","nullable":true},"parent_category_id":{"type":"string","nullable":true},"controls":{"type":"array","items":{"$ref":"#/components/schemas/CloneStandardControlResponse"}},"subcategories":{"type":"array","items":{"$ref":"#/components/schemas/CloneStandardSubcategoryResponse"}}}},"CloneStandardControlResponse":{"type":"object","description":"Control representation in the clone standard response.","properties":{"id":{"type":"string","description":"New control UUID."},"name":{"type":"string"},"index":{"type":"string"},"description":{"type":"string"},"severity":{"type":"string","nullable":true},"category_id":{"type":"string","nullable":true},"rule_ids":{"type":"array","items":{"type":"string"},"description":"Rule IDs associated with this control."}}},"CloneStandardSubcategoryResponse":{"type":"object","description":"Subcategory representation in the clone standard response.","properties":{"id":{"type":"string","description":"New subcategory UUID."},"name":{"type":"string"},"description":{"type":"string","nullable":true},"parent_category_id":{"type":"string","nullable":true},"controls":{"type":"array","items":{"$ref":"#/components/schemas/CloneStandardControlResponse"}}}}}}}
```

## The CloneStandardResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"CloneStandardResponse":{"type":"object","description":"Response model for a cloned compliance standard with full hierarchy.\nReturns the newly created standard with all its deep-copied categories,\nsubcategories, controls, and rule associations.\n","required":["id","name","is_custom","created_by","insert_ts","revision"],"properties":{"id":{"type":"string","description":"New standard UUID."},"name":{"type":"string","description":"Name of the cloned standard."},"version":{"type":"string","nullable":true,"description":"Always null for cloned standards."},"description":{"type":"string","description":"Description of the cloned standard."},"publisher":{"type":"string","nullable":true},"release_date":{"type":"string","nullable":true,"description":"Always null for cloned standards."},"labels":{"type":"array","items":{"type":"string"},"description":"Labels copied from the source standard."},"is_custom":{"type":"boolean","description":"Always true for cloned standards."},"revision":{"type":"integer","format":"int64"},"created_by":{"type":"string"},"modified_by":{"type":"string","nullable":true},"insert_ts":{"type":"integer","format":"int64"},"modify_ts":{"type":"integer","format":"int64","nullable":true},"categories":{"type":"array","items":{"$ref":"#/components/schemas/CloneStandardCategoryResponse"},"description":"Full hierarchy of deep-copied categories with subcategories and controls."}}},"CloneStandardCategoryResponse":{"type":"object","description":"Category representation in the clone standard response.","properties":{"id":{"type":"string","description":"New category UUID."},"name":{"type":"string"},"description":{"type":"string","nullable":true},"parent_category_id":{"type":"string","nullable":true},"controls":{"type":"array","items":{"$ref":"#/components/schemas/CloneStandardControlResponse"}},"subcategories":{"type":"array","items":{"$ref":"#/components/schemas/CloneStandardSubcategoryResponse"}}}},"CloneStandardControlResponse":{"type":"object","description":"Control representation in the clone standard response.","properties":{"id":{"type":"string","description":"New control UUID."},"name":{"type":"string"},"index":{"type":"string"},"description":{"type":"string"},"severity":{"type":"string","nullable":true},"category_id":{"type":"string","nullable":true},"rule_ids":{"type":"array","items":{"type":"string"},"description":"Rule IDs associated with this control."}}},"CloneStandardSubcategoryResponse":{"type":"object","description":"Subcategory representation in the clone standard response.","properties":{"id":{"type":"string","description":"New subcategory UUID."},"name":{"type":"string"},"description":{"type":"string","nullable":true},"parent_category_id":{"type":"string","nullable":true},"controls":{"type":"array","items":{"$ref":"#/components/schemas/CloneStandardControlResponse"}}}}}}}
```

## The PapiStandardResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiStandardResponse":{"type":"object","description":"PAPI response model for a compliance standard.\nFields match be3 PAPI v1 `Standard` schema (snake_case naming).\n","required":["id","name","is_custom","created_by","insert_ts","revision"],"properties":{"id":{"type":"string","description":"Standard unique identifier"},"name":{"type":"string","description":"Standard name"},"description":{"type":"string","description":"Standard description"},"version":{"type":"string","description":"Standard version string"},"publisher":{"type":"string","nullable":true,"description":"Standard publisher/organization"},"release_date":{"type":"string","description":"Release date"},"created_by":{"type":"string","description":"User who created the standard"},"insert_ts":{"type":"integer","format":"int64","description":"Creation timestamp (epoch milliseconds)"},"modify_ts":{"type":"integer","format":"int64","nullable":true,"description":"Last modification timestamp (epoch milliseconds)"},"is_custom":{"type":"boolean","description":"Whether this is a custom standard"},"labels":{"type":"array","items":{"type":"string"},"description":"List of labels for categorization"},"revision":{"type":"integer","format":"int64","description":"Content-addressable revision hash (signed 64-bit integer)"}}}}}}
```

## The PapiStandardCreate object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiStandardCreate":{"type":"object","description":"PAPI request body for creating a standard.","required":["name"],"properties":{"name":{"type":"string","minLength":1,"maxLength":256,"description":"Standard name (unique per tenant)"},"version":{"type":"string","default":"1.0","description":"Standard version string"},"description":{"type":"string","maxLength":2048,"default":"","description":"Standard description"},"publisher":{"type":"string","nullable":true,"description":"Standard publisher/organization"},"release_date":{"type":"string","default":"","description":"Release date string"},"labels":{"type":"array","items":{"type":"string","minLength":1,"maxLength":64},"maxItems":20,"description":"Optional labels (max 20 items, each max 64 chars)"}}}}}}
```

## The PapiStandardUpdate object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiStandardUpdate":{"type":"object","description":"PAPI request body for updating a standard. All fields are optional;\nonly included fields are updated.\n","properties":{"name":{"type":"string","minLength":1,"maxLength":256,"description":"Updated name (must remain unique per tenant)"},"version":{"type":"string","description":"Updated version string"},"description":{"type":"string","maxLength":2048,"description":"Updated description"},"publisher":{"type":"string","nullable":true,"description":"Updated publisher/organization"},"labels":{"type":"array","items":{"type":"string","minLength":1,"maxLength":64},"maxItems":20,"description":"Replaces the entire labels array"}}}}}}
```

## The PapiCategoryResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiCategoryResponse":{"type":"object","description":"PAPI response model for a compliance category.","required":["id","standard_id","name","created_at","created_by"],"properties":{"id":{"type":"string","format":"uuid","description":"System-generated UUID v4"},"standard_id":{"type":"string","format":"uuid","description":"UUID of the parent standard"},"parent_category_id":{"type":"string","format":"uuid","nullable":true,"description":"UUID of the parent category (null for top-level categories)"},"name":{"type":"string","minLength":1,"maxLength":256,"description":"Category name"},"description":{"type":"string","maxLength":2048,"nullable":true,"description":"Optional description"},"created_at":{"type":"integer","description":"Creation timestamp (epoch seconds)"},"modified_at":{"type":"integer","nullable":true,"description":"Last modification timestamp (epoch seconds)"},"created_by":{"type":"string","description":"User who created the resource"},"modified_by":{"type":"string","nullable":true,"description":"User who last modified the resource"}}}}}}
```

## The PapiCategoryCreate object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiCategoryCreate":{"type":"object","description":"PAPI request body for creating a category.","required":["standard_id","name"],"properties":{"standard_id":{"type":"string","format":"uuid","description":"UUID of the parent standard"},"name":{"type":"string","minLength":1,"maxLength":256,"description":"Category name"},"description":{"type":"string","maxLength":2048,"nullable":true,"description":"Optional description"},"parent_category_id":{"type":"string","format":"uuid","nullable":true,"description":"Set to a top-level category UUID to create a subcategory.\nSet to `null` or omit to create a top-level category.\n"}}}}}}
```

## The PapiCategoryUpdate object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiCategoryUpdate":{"type":"object","description":"PAPI request body for updating a category. Only `name` and `description`\ncan be updated; `parent_category_id` is immutable.\n","properties":{"name":{"type":"string","minLength":1,"maxLength":256,"description":"Updated category name"},"description":{"type":"string","maxLength":2048,"nullable":true,"description":"Updated description"}}}}}}
```

## The PapiControlResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiControlResponse":{"type":"object","description":"PAPI response model for a compliance control.\nMatches `PapiControlResponse` Pydantic model (snake_case v2 naming).\n","required":["id","standard_id","name","index","description","is_custom","revision","created_by","insert_ts"],"properties":{"id":{"type":"string","description":"Control unique identifier"},"standard_id":{"type":"string","description":"UUID of the parent standard this control belongs to"},"category_id":{"type":"string","nullable":true,"description":"UUID of the category or subcategory this control belongs to (null if uncategorized)"},"name":{"type":"string","description":"Control name"},"index":{"type":"string","description":"Control index/number within the standard"},"description":{"type":"string","description":"Control description"},"mitigation":{"type":"string","nullable":true,"description":"Mitigation guidance"},"impact":{"type":"string","nullable":true,"description":"Impact description"},"automation_status":{"type":"string","nullable":true,"description":"Automation status"},"audit_procedure":{"type":"string","nullable":true,"description":"Audit procedure"},"severity":{"type":"string","nullable":true,"description":"Control severity level"},"is_custom":{"type":"boolean","description":"Whether this is a custom (user-created) control"},"revision":{"type":"integer","format":"int64","description":"Content-addressable revision hash (signed 64-bit integer)"},"created_by":{"type":"string","description":"User who created the control"},"modified_by":{"type":"string","nullable":true,"description":"User who last modified the control"},"insert_ts":{"type":"integer","format":"int64","description":"Creation timestamp (epoch milliseconds)"},"modify_ts":{"type":"integer","format":"int64","nullable":true,"description":"Last modification timestamp (epoch milliseconds)"},"rule_ids":{"type":"array","items":{"type":"string"},"description":"List of rule IDs associated with this control"}}}}}}
```

## The PapiControlCreate object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiControlCreate":{"type":"object","description":"PAPI request body for creating a single control.\nMatches `PapiCreateControlRequest` Pydantic model.\n","required":["standard_id","name","category_id"],"properties":{"standard_id":{"type":"string","format":"uuid","description":"UUID of the parent standard"},"name":{"type":"string","minLength":1,"maxLength":256,"description":"Control name"},"index":{"type":"string","default":"","description":"Control index/number within the standard (e.g., \"1.1\", \"4.2\")"},"description":{"type":"string","maxLength":2048,"default":"","description":"Control description"},"category_id":{"type":"string","format":"uuid","description":"UUID of the parent category or subcategory (required)"},"mitigation":{"type":"string","nullable":true,"description":"Mitigation guidance"},"impact":{"type":"string","nullable":true,"description":"Impact description"},"automation_status":{"type":"string","nullable":true,"description":"Automation status (e.g., \"automated\", \"manual\")"},"audit_procedure":{"type":"string","nullable":true,"description":"Audit procedure"},"rule_ids":{"type":"array","items":{"type":"string"},"nullable":true,"description":"Optional list of rule IDs to associate with this control"}}}}}}
```

## The PapiControlUpdate object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiControlUpdate":{"type":"object","description":"PAPI request body for updating a single control.\nMatches `PapiUpdateControlRequest` Pydantic model.\nAll fields are optional; only included fields are updated.\n","properties":{"name":{"type":"string","minLength":1,"maxLength":256,"description":"Updated control name"},"description":{"type":"string","maxLength":2048,"description":"Updated description"},"category_id":{"type":"string","format":"uuid","nullable":true,"description":"Updated category or subcategory ID"},"mitigation":{"type":"string","nullable":true,"description":"Updated mitigation guidance"},"impact":{"type":"string","nullable":true,"description":"Updated impact description"},"automation_status":{"type":"string","nullable":true,"description":"Updated automation status"},"audit_procedure":{"type":"string","nullable":true,"description":"Updated audit procedure"},"severity":{"type":"string","nullable":true,"description":"Updated severity level"},"rule_ids":{"type":"array","items":{"type":"string"},"nullable":true,"description":"Optional list of rule IDs to associate with this control (replaces existing associations)"}}}}}}
```

## The PapiBulkDeleteControls object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"PapiBulkDeleteControls":{"type":"object","description":"PAPI request body for bulk deleting controls.","required":["control_ids"],"properties":{"control_ids":{"type":"array","items":{"type":"string"},"description":"Array of control IDs to delete"}}}}}}
```

## The BulkControlResultItem object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"BulkControlResultItem":{"type":"object","description":"Result for a single item in a bulk control operation.","required":["id","success"],"properties":{"id":{"type":"string","description":"Control ID"},"success":{"type":"boolean","description":"Whether the operation succeeded for this control"},"error":{"type":"string","nullable":true,"description":"Error message if the operation failed for this control"}}}}}}
```

## The BulkControlResult object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"BulkControlResult":{"type":"object","description":"Aggregated result of a bulk control operation (create, update, or delete).\nContains two arrays: `succeeded` lists controls that were processed successfully,\nand `failed` lists controls that encountered errors.\n","required":["succeeded","failed"],"properties":{"succeeded":{"type":"array","items":{"$ref":"#/components/schemas/BulkControlResultItem"},"description":"Controls that were successfully processed"},"failed":{"type":"array","items":{"$ref":"#/components/schemas/BulkControlResultItem"},"description":"Controls that failed processing (each includes an `error` message)"}}},"BulkControlResultItem":{"type":"object","description":"Result for a single item in a bulk control operation.","required":["id","success"],"properties":{"id":{"type":"string","description":"Control ID"},"success":{"type":"boolean","description":"Whether the operation succeeded for this control"},"error":{"type":"string","nullable":true,"description":"Error message if the operation failed for this control"}}}}}}
```

## The BulkUpdateControlItem object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"BulkUpdateControlItem":{"type":"object","description":"Single item in a bulk update controls request. Must include `control_id` to identify\nthe control to update. All other fields are optional; only included fields are updated.\n","required":["control_id"],"properties":{"control_id":{"type":"string","description":"UUID of the control to update"},"name":{"type":"string","minLength":1,"maxLength":256,"description":"Updated control name"},"description":{"type":"string","maxLength":2048,"description":"Updated description"},"category_id":{"type":"string","format":"uuid","nullable":true,"description":"Updated category or subcategory ID"},"mitigation":{"type":"string","nullable":true,"description":"Updated mitigation guidance"},"impact":{"type":"string","nullable":true,"description":"Updated impact description"},"automation_status":{"type":"string","nullable":true,"description":"Updated automation status"},"audit_procedure":{"type":"string","nullable":true,"description":"Updated audit procedure"},"severity":{"type":"string","nullable":true,"description":"Updated severity level"},"rule_ids":{"type":"array","items":{"type":"string"},"nullable":true,"description":"Optional list of rule IDs to associate with this control (replaces existing associations)"}}}}}}
```

## The ErrorResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ErrorResponse":{"type":"object","properties":{"reply":{"type":"object","properties":{"err_code":{"type":"integer","description":"Error code"},"err_msg":{"type":"string","description":"Error message describing what went wrong"},"err_extra":{"type":"object","description":"Additional error details"}},"required":["err_code","err_msg"]}}}}}}
```

## The ImportJobResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ImportJobResponse":{"type":"object","required":["job_id","status","created_at"],"properties":{"job_id":{"type":"string","format":"uuid"},"status":{"type":"string","enum":["pending"]},"created_at":{"type":"string","format":"date-time"}}}}}}
```

## The ImportStandardResult object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ImportStandardResult":{"type":"object","required":["folder","standard_name","status"],"properties":{"folder":{"type":"string"},"standard_name":{"type":"string"},"status":{"type":"string","enum":["success","failed"]},"standard_id":{"type":"string","format":"uuid"},"categories_created":{"type":"integer"},"controls_created":{"type":"integer"},"error":{"type":"object","properties":{"code":{"type":"string"},"message":{"type":"string"}}}}}}}}
```

## The ImportStatusResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ImportStatusResponse":{"type":"object","required":["job_id","status","created_at"],"properties":{"job_id":{"type":"string","format":"uuid"},"status":{"type":"string","enum":["pending","processing","completed","failed"]},"created_at":{"type":"string","format":"date-time"},"completed_at":{"type":"string","format":"date-time","nullable":true},"total_standards":{"type":"integer"},"processed_standards":{"type":"integer"},"results":{"type":"array","items":{"$ref":"#/components/schemas/ImportStandardResult"}}}},"ImportStandardResult":{"type":"object","required":["folder","standard_name","status"],"properties":{"folder":{"type":"string"},"standard_name":{"type":"string"},"status":{"type":"string","enum":["success","failed"]},"standard_id":{"type":"string","format":"uuid"},"categories_created":{"type":"integer"},"controls_created":{"type":"integer"},"error":{"type":"object","properties":{"code":{"type":"string"},"message":{"type":"string"}}}}}}}}
```

## The ExportRequest object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ExportRequest":{"type":"object","properties":{"standard_ids":{"type":"array","items":{"type":"string","format":"uuid"}}}}}}}
```

## The ExportJobResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ExportJobResponse":{"type":"object","required":["job_id","status","created_at"],"properties":{"job_id":{"type":"string","format":"uuid"},"status":{"type":"string","enum":["pending"]},"created_at":{"type":"string","format":"date-time"}}}}}}
```

## The ExportStatusResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ExportStatusResponse":{"type":"object","required":["job_id","status","created_at"],"properties":{"job_id":{"type":"string","format":"uuid"},"status":{"type":"string","enum":["pending","processing","completed","failed"]},"created_at":{"type":"string","format":"date-time"},"completed_at":{"type":"string","format":"date-time","nullable":true},"total_standards":{"type":"integer"},"processed_standards":{"type":"integer"},"download_url":{"type":"string","nullable":true}}}}}}
```

## The GetAssessmentProfilesRequest object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"GetAssessmentProfilesRequest":{"type":"object","required":["request_data"],"properties":{"request_data":{"type":"object","properties":{"filters":{"type":"array","items":{"$ref":"#/components/schemas/AssessmentProfileFilter"}},"sort":{"$ref":"#/components/schemas/AssessmentProfileSortObject"},"search_from":{"type":"integer","minimum":0,"default":0,"description":"Zero-based index of the first assessment profile to return. Use with `search_to` to page through results. For example, `search_from: 0` starts at the first assessment profile; `search_from: 50` skips the first 50."},"search_to":{"type":"integer","minimum":1,"default":100,"description":"Zero-based index marking the end of the page (exclusive). The response includes assessment profiles from `search_from` up to, but not including, `search_to`. For example, `search_from: 0` and `search_to: 50` returns the first 50 assessment profiles."}}}}},"AssessmentProfileFilter":{"type":"object","properties":{"field":{"type":"string","description":"Identifies the assessment profile field the filter should match. Filters are based on the following keywords:\n- `name`: Assessment profile name\n- `standard_name` : Standard name\n- `description`: Assessment profile description\n- `asset_group_name`: Asset Group name\n- `created_by`: Creator of the assessment profile\n- `modified_by`: Modifier of the assessment profile\n- `id`: Assessment profile ID\n- `report_type`: Report type\n- `standard_id`: Standard ID\n- `creation_time`: Assessment profile's creation time\n- `modification_time`: Assessment profile's modification time\n- `enabled`: Whether the assessment profile is enabled\n- `asset_group_id`: Asset Group ID"},"operator":{"type":"string","description":"Identifies the comparison operator you want to use for this filter. Valid keywords are:\n\n`eq` / `neq` / `contains` / `not_contains`\n\n- `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`: String\n\n`gte`, `lte`, `range`, `relative_timestamp`\n- `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds\n\n`in`\n- `enabled`: valid values are `yes` or `no`\n\n`eq` / `neq`\n- `asset_group_id`: String"},"value":{"oneOf":[{"type":"string","description":"When the `field` value is one of the following, the `value` is type string: `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`, `asset_group_id`"},{"type":"integer","description":"When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`"},{"enum":["yes","no"],"description":"When the `field` value is one of the following, the `value` is type enum: `enabled`"}],"description":"Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter"}}},"AssessmentProfileSortObject":{"type":"object","properties":{"field":{"type":"string","enum":["name","category","subcategory","creation_time","created_by","modified_by","modified_ts","id","description","standard_name","standard_id","enabled","asset_group_name","modification_time","report_type"],"default":"creation_time","description":"Sort according to this field"},"keyword":{"type":"string","enum":["asc","desc"],"default":"asc","description":"Sort in ascending (`asc`) or descending (`desc`) order"}}}}}}
```

## The EditAssessmentProfileRequest object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"EditAssessmentProfileRequest":{"type":"object","required":["request_data"],"properties":{"request_data":{"type":"object","required":["id"],"properties":{"id":{"type":"string","description":"Assessment profile ID"},"enabled":{"oneOf":[{"type":"string","enum":["yes","no"],"description":"Whether the assessment profile is enabled. Valid values are:\n- `yes`\n- `no`"},{"type":"boolean","description":"Whether the assessment profile is enabled"}],"description":"Enable or disable the assessment profile"},"profile_name":{"type":"string","description":"Name of the assessment profile"},"description":{"type":"string","description":"Description of the assessment profile"},"report_targets":{"type":"array","description":"List of email addresses for reports","items":{"type":"string","format":"email"}},"report_type":{"type":"string","enum":["ALL","PDF","CSV","NONE"],"description":"Type of reporting. Valid values include:\n- `ALL`\n- `PDF`\n- `CSV`\n- `NONE`"},"evaluation_frequency":{"type":"string","description":"Cron expression for assessment report evaluation frequency","format":"cron"},"asset_group_id":{"type":"integer","description":"Asset group ID"},"standard_id":{"type":"string","description":"Compliance standard ID"}}}}}}}}
```

## The AssessmentProfileFilter object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssessmentProfileFilter":{"type":"object","properties":{"field":{"type":"string","description":"Identifies the assessment profile field the filter should match. Filters are based on the following keywords:\n- `name`: Assessment profile name\n- `standard_name` : Standard name\n- `description`: Assessment profile description\n- `asset_group_name`: Asset Group name\n- `created_by`: Creator of the assessment profile\n- `modified_by`: Modifier of the assessment profile\n- `id`: Assessment profile ID\n- `report_type`: Report type\n- `standard_id`: Standard ID\n- `creation_time`: Assessment profile's creation time\n- `modification_time`: Assessment profile's modification time\n- `enabled`: Whether the assessment profile is enabled\n- `asset_group_id`: Asset Group ID"},"operator":{"type":"string","description":"Identifies the comparison operator you want to use for this filter. Valid keywords are:\n\n`eq` / `neq` / `contains` / `not_contains`\n\n- `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`: String\n\n`gte`, `lte`, `range`, `relative_timestamp`\n- `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds\n\n`in`\n- `enabled`: valid values are `yes` or `no`\n\n`eq` / `neq`\n- `asset_group_id`: String"},"value":{"oneOf":[{"type":"string","description":"When the `field` value is one of the following, the `value` is type string: `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`, `asset_group_id`"},{"type":"integer","description":"When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`"},{"enum":["yes","no"],"description":"When the `field` value is one of the following, the `value` is type enum: `enabled`"}],"description":"Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter"}}}}}}
```

## The AssessmentProfileSortObject object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssessmentProfileSortObject":{"type":"object","properties":{"field":{"type":"string","enum":["name","category","subcategory","creation_time","created_by","modified_by","modified_ts","id","description","standard_name","standard_id","enabled","asset_group_name","modification_time","report_type"],"default":"creation_time","description":"Sort according to this field"},"keyword":{"type":"string","enum":["asc","desc"],"default":"asc","description":"Sort in ascending (`asc`) or descending (`desc`) order"}}}}}}
```

## The AssetSortObject object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssetSortObject":{"type":"object","properties":{"field":{"type":"string","enum":["asset_name","asset_type","status","rule_name","control_name","severity","rule_type"],"description":"Field to sort by","default":"asset_name"},"keyword":{"type":"string","enum":["asc","desc"],"default":"asc","description":"Sort direction"}}}}}}
```

## The AssessmentProfile object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssessmentProfile":{"type":"object","properties":{"id":{"type":"string","description":"Assessment profile ID"},"name":{"type":"string","description":"Assessment profile name"},"description":{"type":"string","description":"Description of the assessment profile"},"enabled":{"type":"boolean","description":"Whether the assessment profile is enabled"},"standard_id":{"type":"string","description":"Standard ID"},"standard_name":{"type":"string","description":"Standard name"},"asset_group_id":{"type":"integer","description":"Asset Group ID"},"asset_group_name":{"type":"string","description":"Asset Group name"},"report_type":{"type":"string","description":"Report type"},"report_targets":{"type":"array","items":{"type":"string","format":"email"}},"evaluation_frequency":{"type":"string"},"creation_time":{"type":"string","format":"date-time","description":"Assessment profile creation time"},"modification_time":{"type":"string","format":"date-time","description":"Assessment profile modification time"},"created_by":{"type":"string","description":"Assessment profile creator"},"modified_by":{"type":"string","description":"Assesment profile modified by"}}}}}}
```

## The AssessmentProfilesResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssessmentProfilesResponse":{"type":"object","properties":{"reply":{"type":"object","properties":{"total_count":{"type":"integer","description":"Total number of records"},"result_count":{"type":"integer","description":"Number of records matching the filter + paging"},"assessment_profiles":{"type":"array","items":{"$ref":"#/components/schemas/AssessmentProfile"}}}}}},"AssessmentProfile":{"type":"object","properties":{"id":{"type":"string","description":"Assessment profile ID"},"name":{"type":"string","description":"Assessment profile name"},"description":{"type":"string","description":"Description of the assessment profile"},"enabled":{"type":"boolean","description":"Whether the assessment profile is enabled"},"standard_id":{"type":"string","description":"Standard ID"},"standard_name":{"type":"string","description":"Standard name"},"asset_group_id":{"type":"integer","description":"Asset Group ID"},"asset_group_name":{"type":"string","description":"Asset Group name"},"report_type":{"type":"string","description":"Report type"},"report_targets":{"type":"array","items":{"type":"string","format":"email"}},"evaluation_frequency":{"type":"string"},"creation_time":{"type":"string","format":"date-time","description":"Assessment profile creation time"},"modification_time":{"type":"string","format":"date-time","description":"Assessment profile modification time"},"created_by":{"type":"string","description":"Assessment profile creator"},"modified_by":{"type":"string","description":"Assesment profile modified by"}}}}}}
```

## The AssessmentProfileResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssessmentProfileResponse":{"$ref":"#/components/schemas/AssessmentProfile"},"AssessmentProfile":{"type":"object","properties":{"id":{"type":"string","description":"Assessment profile ID"},"name":{"type":"string","description":"Assessment profile name"},"description":{"type":"string","description":"Description of the assessment profile"},"enabled":{"type":"boolean","description":"Whether the assessment profile is enabled"},"standard_id":{"type":"string","description":"Standard ID"},"standard_name":{"type":"string","description":"Standard name"},"asset_group_id":{"type":"integer","description":"Asset Group ID"},"asset_group_name":{"type":"string","description":"Asset Group name"},"report_type":{"type":"string","description":"Report type"},"report_targets":{"type":"array","items":{"type":"string","format":"email"}},"evaluation_frequency":{"type":"string"},"creation_time":{"type":"string","format":"date-time","description":"Assessment profile creation time"},"modification_time":{"type":"string","format":"date-time","description":"Assessment profile modification time"},"created_by":{"type":"string","description":"Assessment profile creator"},"modified_by":{"type":"string","description":"Assesment profile modified by"}}}}}}
```

## The GetAssessmentResultsRequest object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"GetAssessmentResultsRequest":{"type":"object","properties":{"request_data":{"type":"object","properties":{"filters":{"type":"array","items":{"$ref":"#/components/schemas/AssessmentResultFilterObject"},"description":"Array of filter objects"}}}},"required":["request_data"]},"AssessmentResultFilterObject":{"type":"object","description":"Filter object for querying assessment results","required":["field","operator","value"],"properties":{"field":{"type":"string","enum":["labels"],"description":"Field to filter on (only 'labels' is supported)"},"operator":{"type":"string","enum":["contains","not_contains"],"description":"Filter operator to apply. Valid values include:\n- `contains`\n- `not_contains`"},"value":{"type":"string","description":"Value to filter by"}}}}}}
```

## The AssessmentResultsResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssessmentResultsResponse":{"type":"object","properties":{"reply":{"type":"object","properties":{"total_count":{"type":"integer","description":"Total number of assessment results available"},"result_count":{"type":"integer","description":"Number of assessment results matching the applied filters"},"standard_filter_count":{"type":"integer","description":"Count from standard filter processing"},"standard_total_count":{"type":"integer","description":"Total count from standard processing"},"data":{"type":"array","items":{"$ref":"#/components/schemas/AssessmentResult"},"description":"Array of assessment profile results"}}}}},"AssessmentResult":{"type":"object","description":"Individual assessment profile result data"}}}}
```

## The AssessmentResult object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssessmentResult":{"type":"object","description":"Individual assessment profile result data"}}}}
```

## The GetAssetsRequest object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"GetAssetsRequest":{"type":"object","required":["request_data"],"properties":{"request_data":{"type":"object","required":["assessment_profile_revision","last_evaluation_time"],"properties":{"assessment_profile_revision":{"type":"string","description":"Assessment profile revision identifier"},"last_evaluation_time":{"type":"integer","format":"int64","description":"Last evaluation timestamp in epoch format"},"filters":{"type":"array","description":"Array of filter objects for filtering assets","items":{"$ref":"#/components/schemas/AssetFilterObject"}},"sort":{"$ref":"#/components/schemas/AssetSortObject"},"search_from":{"type":"integer","minimum":0,"default":0,"description":"Starting index for pagination"},"search_to":{"type":"integer","minimum":1,"default":100,"description":"Ending index for pagination"}}}}},"AssetFilterObject":{"type":"object","description":"Filter object for querying compliance assets","required":["field","operator","value"],"properties":{"field":{"type":"string","enum":["asset_name","asset_type","status","rule_name","control_name","severity","rule_type","SEVERITY","ASSET_NAME","ASSET_TYPE","STATUS","RULE_NAME","CONTROL_NAME","RULE_TYPE"],"description":"Field to filter on"},"operator":{"type":"string","description":"Filter operator to apply"},"value":{"type":"string","description":"Value to filter by"}},"allOf":[{"if":{"properties":{"field":{"enum":["asset_name","rule_name","control_name","rule_type","ASSET_NAME","RULE_NAME","CONTROL_NAME","RULE_TYPE"]}}},"then":{"properties":{"operator":{"enum":["eq","neq","contains","not_contains"]}}}},{"if":{"properties":{"field":{"enum":["asset_type","status","severity","ASSET_TYPE","STATUS","SEVERITY"]}}},"then":{"properties":{"operator":{"enum":["eq","neq"]}}}},{"if":{"properties":{"field":{"enum":["status","STATUS"]}}},"then":{"properties":{"value":{"enum":["Failed","Passed","Not Assessed"]}}}},{"if":{"properties":{"field":{"enum":["severity","SEVERITY"]}}},"then":{"properties":{"value":{"enum":["low","medium","high","critical","info","informational"]}}}}]},"AssetSortObject":{"type":"object","properties":{"field":{"type":"string","enum":["asset_name","asset_type","status","rule_name","control_name","severity","rule_type"],"description":"Field to sort by","default":"asset_name"},"keyword":{"type":"string","enum":["asc","desc"],"default":"asc","description":"Sort direction"}}}}}}
```

## The AssetsResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssetsResponse":{"type":"object","properties":{"reply":{"type":"object","properties":{"total_count":{"type":"integer","description":"Total number of assets available"},"result_count":{"type":"integer","description":"Number of assets matching the applied filters + paging"},"filter_count":{"type":"integer","description":"Number of assets matching the applied filters"},"assets":{"type":"array","description":"Array of compliance assets","items":{"$ref":"#/components/schemas/ComplianceAsset"}}}}}},"ComplianceAsset":{"type":"object","description":"Compliance asset information","properties":{"ASSET_ID":{"type":"string","description":"Identifier for the asset"},"ASSET_NAME":{"type":"string","description":"Name of the asset"},"ASSET_TYPE":{"type":"string","description":"Type of the asset"},"STATUS":{"type":"string","enum":["FAILED","PASSED","NOT_ASSESSED"],"description":"Compliance status of the asset"},"RULE_NAME":{"type":"string","description":"Name of the compliance rule"},"CONTROL":{"type":"string","description":"Associated compliance control"},"RULE_REVISION_ID":{"type":"string","description":"Identifier for the compliance rule"},"CONTROL_REVISION_ID":{"type":"integer","format":"int64","description":"Identifier for the associated compliance control"},"SOURCE":{"type":"string","description":"Asset source"},"SEVERITY":{"type":"string","enum":["low","medium","high","critical"],"description":"Severity level of the compliance issue"},"RULE_TYPE":{"type":"string","description":"Type of the compliance rule"},"PROVIDER":{"type":"string","description":"Cloud provider"},"REGION":{"type":"string","description":"Geographic region"},"REALM":{"type":"string","description":"Realm identifier"},"TAGS":{"type":"object","additionalProperties":{"type":"string"},"description":"Asset tags"},"ORGANIZATION":{"type":"string","nullable":true,"description":"Organization identifier"},"ASSET_STRONG_ID":{"type":"string","description":"Strong identifier for the asset"}}}}}}
```

## The ComplianceAsset object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ComplianceAsset":{"type":"object","description":"Compliance asset information","properties":{"ASSET_ID":{"type":"string","description":"Identifier for the asset"},"ASSET_NAME":{"type":"string","description":"Name of the asset"},"ASSET_TYPE":{"type":"string","description":"Type of the asset"},"STATUS":{"type":"string","enum":["FAILED","PASSED","NOT_ASSESSED"],"description":"Compliance status of the asset"},"RULE_NAME":{"type":"string","description":"Name of the compliance rule"},"CONTROL":{"type":"string","description":"Associated compliance control"},"RULE_REVISION_ID":{"type":"string","description":"Identifier for the compliance rule"},"CONTROL_REVISION_ID":{"type":"integer","format":"int64","description":"Identifier for the associated compliance control"},"SOURCE":{"type":"string","description":"Asset source"},"SEVERITY":{"type":"string","enum":["low","medium","high","critical"],"description":"Severity level of the compliance issue"},"RULE_TYPE":{"type":"string","description":"Type of the compliance rule"},"PROVIDER":{"type":"string","description":"Cloud provider"},"REGION":{"type":"string","description":"Geographic region"},"REALM":{"type":"string","description":"Realm identifier"},"TAGS":{"type":"object","additionalProperties":{"type":"string"},"description":"Asset tags"},"ORGANIZATION":{"type":"string","nullable":true,"description":"Organization identifier"},"ASSET_STRONG_ID":{"type":"string","description":"Strong identifier for the asset"}}}}}}
```

## The AssessmentResultFilterObject object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssessmentResultFilterObject":{"type":"object","description":"Filter object for querying assessment results","required":["field","operator","value"],"properties":{"field":{"type":"string","enum":["labels"],"description":"Field to filter on (only 'labels' is supported)"},"operator":{"type":"string","enum":["contains","not_contains"],"description":"Filter operator to apply. Valid values include:\n- `contains`\n- `not_contains`"},"value":{"type":"string","description":"Value to filter by"}}}}}}
```

## The AssetFilterObject object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"AssetFilterObject":{"type":"object","description":"Filter object for querying compliance assets","required":["field","operator","value"],"properties":{"field":{"type":"string","enum":["asset_name","asset_type","status","rule_name","control_name","severity","rule_type","SEVERITY","ASSET_NAME","ASSET_TYPE","STATUS","RULE_NAME","CONTROL_NAME","RULE_TYPE"],"description":"Field to filter on"},"operator":{"type":"string","description":"Filter operator to apply"},"value":{"type":"string","description":"Value to filter by"}},"allOf":[{"if":{"properties":{"field":{"enum":["asset_name","rule_name","control_name","rule_type","ASSET_NAME","RULE_NAME","CONTROL_NAME","RULE_TYPE"]}}},"then":{"properties":{"operator":{"enum":["eq","neq","contains","not_contains"]}}}},{"if":{"properties":{"field":{"enum":["asset_type","status","severity","ASSET_TYPE","STATUS","SEVERITY"]}}},"then":{"properties":{"operator":{"enum":["eq","neq"]}}}},{"if":{"properties":{"field":{"enum":["status","STATUS"]}}},"then":{"properties":{"value":{"enum":["Failed","Passed","Not Assessed"]}}}},{"if":{"properties":{"field":{"enum":["severity","SEVERITY"]}}},"then":{"properties":{"value":{"enum":["low","medium","high","critical","info","informational"]}}}}]}}}}
```

## The Filter object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"Filter":{"type":"object","required":["field","operator","value"],"properties":{"field":{"type":"string","enum":["name","category","subcategory","is_custom","creation_time","created_by","modified_by","modification_time","id","description"],"description":"Identifies the compliance control field the filter should match. Filters are based on the following keywords:\n- `name`: Compliance control name\n- `category` : Compliance control category\n- `subcategory`: Compliance control subcategory\n- `description`: Compliance control description\n- `created_by`: Creator of the compliance control\n- `modified_by`: Modifier of the compliance control\n- `id`: Compliance control ID\n- `creation_time`: Compliance control's creation time\n- `modification_time`: Compliance control's modification time\n- `is_custom`: Whether the compliance control is custom"},"operator":{"enum":["eq","neq","contains","not_contains","gte","lte","range","relative_timestamp","in"],"description":"Identifies the comparison operator you want to use for this filter. Valid keywords are:\n\n`eq` / `neq` / `contains` / `not_contains`: \n- `name`, `category`, `subcategory`, `created_by`, `modified_by`, `id`, `description`: String\n\n`gte`, `lte`, `range`, `relative_timestamp`: \n- `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds\n\n`in`:\n- `is_custom`: valid values are `yes` or `no`"},"value":{"oneOf":[{"type":"string","description":"When the `field` value is one of the following, the `value` is type string: `name`, `category`, `subcategory`, `created_by`, `modified_by`, `id`, `description`"},{"type":"integer","description":"When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`"},{"enum":["yes","no"],"description":"When the `field` value is one of the following, the `value` is type enum: `is_custom`"}],"description":"Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter."}}}}}}
```

## The Control object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"Control":{"type":"object","properties":{"id":{"type":"string","description":"Compliance control ID"},"name":{"type":"string","description":"Compliance control name"},"description":{"type":"string","description":"Description of the ompliance control"},"category":{"type":"string","description":"Compliance control category"},"subcategory":{"type":"string","description":"Compliance control subcategory"},"creation_time":{"type":"integer","format":"int64","description":"Creation timestamp"},"modification_time":{"type":"integer","format":"int64","description":"Last modification timestamp"},"created_by":{"type":"string","description":"User who created the control"},"modified_by":{"type":"string","description":"User who last modified the control"},"is_custom":{"type":"boolean","description":"Whether this is a custom control"}}}}}}
```

## The ComplianceReport object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ComplianceReport":{"type":"object","description":"Archived compliance assessment report","properties":{"REPORT_ID":{"type":"integer","description":"Report ID. Use it as `report_id` in **Generate a download link for a compliance report**."},"STANDARD_NAME":{"type":"string","description":"Compliance standard name"},"ASSESSMENT_PROFILE":{"type":"string","description":"Assessment profile name"},"ASSET_GROUP":{"type":"string","description":"Asset group name"},"SCORE":{"type":"number","description":"Compliance score"},"CONTROLS_STATUS":{"type":"array","description":"Number of controls per status","items":{"type":"object","properties":{"count":{"type":"integer"},"value":{"type":"string"},"pretty_name":{"type":"string"}}}},"FAILED_CONTROLS_SEVERITY":{"type":"array","description":"Severity breakdown of failed controls","items":{"type":"object","properties":{"count":{"type":"integer"},"value":{"type":"string"},"pretty_name":{"type":"string"}}}},"EVALUATION_TIME":{"type":"integer","format":"int64","description":"Evaluation time, epoch milliseconds (UTC)"},"ASSESSMENT_PROFILE_ID":{"type":"string","description":"Assessment profile ID"},"CSV_FILE_DELETED":{"type":"boolean","description":"`true` when the CSV file is no longer available for download (by default, 3 days after the evaluation time)"}}}}}}
```

## The ReportFilter object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ReportFilter":{"type":"object","required":["field","operator","value"],"properties":{"field":{"enum":["standard_name","assessment_profile_name","asset_group_name","score","evaluation_time"],"description":"Identifies the compliance report field the filter should match. Filters are based on the following keywords:\n- `standard_name`: Standard name\n- `assessment_profile_name`: Assessment profile name\n- `asset_group_name`: Asset Group name\n- `score`: Compliance score\n- `evaluation_time`: Evaluation time"},"operator":{"enum":["eq","neq","contains","not_contains","gte","lte","range","relative_timestamp"],"description":"Identifies the comparison operator you want to use for this filter. Valid keywords are:\n\n`eq` / `neq` / `contains` / `not_contains`: \n- `standard_name`, `assessment_profile_name`, `asset_group_name`: String\n\n`gte` / `lte` / `range` / `relative_timestamp`: \n- `evaluation_time``: Integer in timestamp epoch milliseconds\n\n`gte` / `lte` / `eq` / `neq`:\n- `score`: Integer"},"value":{"oneOf":[{"type":"string","description":"When the `field` value is one of the following, the `value` is type string: `standard_name`, `assessment_profile_name`, `asset_group_name`"},{"type":"integer","description":"When the `field` value is one of the following, the `value` is type integer: `evaluation_time`, `score`"}],"description":"Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter."}}}}}}
```

## The Rule object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"Rule":{"type":"object","required":["name","type","logical_id","scannable_assets","generate_findings","generate_issues","generate_scan_logs"],"properties":{"name":{"type":"string","description":"Rule name"},"description":{"type":"string","description":"Description of the rule"},"type":{"type":"string","description":"Rule type. `k8s` is deprecated; use `Kubernetes`. `CI_CD` is deprecated; use `CI/CD`.","enum":["Identity","k8s","Kubernetes","VM","Config","Data","CI_CD","CI/CD","AI","ASM","Graph","Saas"]},"logical_id":{"type":"string","description":"Logical identifier for the rule"},"severity":{"type":"string","description":"Rule severity level","enum":["low","medium","high","critical"],"default":"low"},"scannable_assets":{"type":"array","description":"List of scannable asset types","items":{"type":"string"}},"remediation_steps":{"type":"string","description":"Steps to remediate violations"},"generate_findings":{"type":"boolean","description":"Whether to generate findings for this rule"},"generate_issues":{"type":"boolean","description":"Whether to generate issues for this rule"},"generate_scan_logs":{"type":"boolean","description":"Whether to generate scan logs for this rule"}}}}}}
```

## The Error object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"Error":{"type":"object","properties":{"reply":{"type":"object","properties":{"err_code":{"type":"integer","description":"Error code"},"err_msg":{"type":"string","description":"Error message"},"err_extra":{"type":"object","description":"Additional error details"}}}}}}}}
```

## The Findings object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"Findings":{"title":"Findings","type":"object","properties":{"ids":{"type":"array","items":{"type":"string"}}}}}}}
```

## The Issues object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"Issues":{"type":"array","items":{"type":"object","properties":{"name":{"type":"string","description":"Severity name"},"pretty_name":{"type":"string"},"value":{"type":"integer","description":"The number of issues with this level of severity"},"ids":{"type":"array","description":"List of issue IDs with this level of severity","items":{"type":"string"}}}}}}}}
```

## The SuccessResponse object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"SuccessResponse":{"type":"object","properties":{"success":{"type":"boolean","description":"Operation success status"}}}}}}
```

## The Standard object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"Standard":{"type":"object","properties":{"id":{"type":"string","description":"Standard ID"},"name":{"type":"string","description":"Standard name"},"description":{"type":"string","description":"Description of the standard"},"publisher":{"type":"string","description":"Standard publisher/organization"},"labels":{"type":"array","description":"List of labels for categorization","items":{"type":"string"}},"insertion_time":{"type":"integer","format":"int64","description":"Creation timestamp (epoch)"},"created_by":{"type":"string","description":"User who created the standard"},"is_custom":{"type":"boolean","description":"Whether this is a custom standard"},"controls_count":{"type":"integer","description":"Number of associated controls"},"controls_ids":{"type":"array","description":"List of associated control IDs","items":{"type":"string"}}}}}}}
```

## The StandardFilter object

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"StandardFilter":{"type":"object","required":["field","operator","value"],"properties":{"field":{"type":"string","enum":["name","id","publisher","is_custom","insertion_time","created_by","labels"],"description":"Identifies the compliance standard field the filter should match. Filters are based on the following keywords:\n- `name`: Compliance standard name\n- `id`: Compliance standard ID\n- `publisher`: Compliance standard publisher\n- `created_by`: User who created the compliance standard\n- `insertion_time`: When the compliance standard was created\n- `is_custom`: Whether the compliance standard is custom\n- `labels`: Compliance standard labels"},"operator":{"enum":["eq","neq","contains","not_contains","gte","lte","range","relative_timestamp","in"],"description":"Identifies the comparison operator you want to use for this filter. Valid keywords are:\n\n`eq` / `neq` / `contains` / `not_contains`: \n- `name`, `id`, `publisher`, `created_by`: String\n\n`gte` / `lte` / `range` / `relative_timestamp`: \n- `insertion_time``: Integer in timestamp epoch milliseconds\n\n`in`:\n- `is_custom`: Enum with possible values of `yes` or `no`\n\n`contains` / `not_contains`:\n- `labels`: Array of strings"},"value":{"oneOf":[{"type":"string","description":"When the `field` value is one of the following, the `value` is type string: `name`, `id`, `publisher`, `created_by`"},{"type":"integer","description":"When the `field` value is one of the following, the `value` is type integer: `insertion_time`"},{"enum":["yes","no"],"description":"When the `field` value is one of the following, the `value` is type enum: `is_custom`"},{"type":"array","description":"When the `field` value is one of the following, the `value` is an array of strings: `labels`","items":{"type":"string"}}],"description":"Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter."}}}}}}
```
