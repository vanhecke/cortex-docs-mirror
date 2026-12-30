# Applications

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Applications
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/applications
Part: 9 of 9
```yaml
security: []
paths:
  "/public_api/appsec/v1/application/import":
    post:
      summary: Bulk import applications from CSV
      tags:
      - Applications
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ImportApplicationsResponse"
      operationId: ImportApplications
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        required: true
        description: "{api_key}"
      - schema:
          type: string
        in: header
        required: true
        name: x-xdr-auth-id
        description: "{api_key_id}"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/CsvImportRequest"
      description: "Creates or updates Business Application assets using CSV content included as a string in the JSON request body.\n\nEach CSV row is processed as follows:\n\n- Creates a new application if the row describes a new application.\n- Updates an existing application if the row matches an existing application.\n- Skips the row with a warning if it cannot be applied.\n\nRows that create or update applications are processed asynchronously by a background job.\n\n**How rows are matched to existing applications**\n\nEach row is identified by its `name` together with its asset selection (`provider`, `section`, `filterType`, and `criteriaValues`). The order of values in `criteriaValues` does not matter.\n\n- If neither the name nor the asset selection exists in the tenant, the row creates a new application.\n- If both the name and the asset selection match the same existing application, the row updates that application.\n- In any other case, the row is skipped with a warning. You cannot rename an application or change its asset selection through import.\n- Deleted applications are not considered existing applications.\n- When `filterType` is `REPOSITORY`, each URL in `criteriaValues` must exactly match the URL of an existing repository, including letter case and trailing slashes.\n\n**Updating existing applications**\n\n- Only the fields whose values differ from the stored values are updated. If all values are identical, the row is skipped with the `NO_CHANGES` warning.\n- Multi-value fields, such as owners, `type`, and `deploymentType`, are compared regardless of value order.\n- The CSV row replaces the stored values. An empty cell is not ignored:\n  - An empty `description`, `businessUnit`, `notificationLink`, `ticketingLink`, owner, or `tags` cell clears the stored value.\n  - An empty `businessCriticality`, `status`, `type`, `deploymentType`, `dataClassification`, or `applicationExposure` cell resets the field to its default value.\n- To keep the current value of a field, include that value in the row.\n\n**Prerequisite**\n\nBefore importing applications, call the `GET /public_api/appsec/v1/application/csv-template` to download the CSV template. Use the template to ensure that your CSV contains the required columns and follows the expected format.\n\n**Required and Optional Fields**\n\n- **Required fields**: The following five fields are required because each application requires an identity (`name`) and at least one core asset selection rule (`section`, `provider`, `filterType`, and `criteriaValues`) to anchor the application graph.\n  - `name`\n  - `provider`\n  - `section`\n  - `filterType`\n  - `criteriaValues`\n \n- **Optional fields**: The following fields are optional; `description`, `businessCriticality`, `status`, `type`, `businessUnit`, `businessOwners`, `vpEngOwners`, `securityChampionOwners`, `devopsItOwners`, `notificationLink`, `ticketingLink`, `deploymentType`, `dataClassification`, `applicationExposure`, and `tags`.\n  - You can leave optional fields blank (empty cells between commas). When a value is omitted, the backend applies the corresponding default value: businessCriticality `Medium`, status `ACTIVE`, type `SAAS`, deploymentType `N/A`, dataClassification `UNKNOWN`, and applicationExposure `UNKNOWN`. Other omitted fields are left empty. This applies both to new applications and to updated applications.\n \n**CSV format requirements** \n\nFollow these rules when preparing the CSV payload:\n\n- Column order must exactly match the template returned by `GET /public_api/appsec/v1/application/csv-template` endpoint.\n- Use a pipe (`|`) delimiter to separate multiple values within a single cell, such as multiple owners or types.\n- Tags use `key:value` format. Separate multiple tags with pipes. For example, `env:production|cost-center:secops`.\n- Kubernetes namespace cells use `cluster::namespace` format. When `filterType` is `K8S_NAMESPACE`, format each `criteriaValues` entry as  `cluster_name::namespace_name`. For example, `prod-us-east-1-eks::ingress-nginx`. This ensures that namespaces are uniquely identified across clusters.\n- When `filterType` is `RESOURCE_TAG`, format each `criteriaValues` entry as `key~!~value`. For example, `env~!~production`.\n- When `filterType` is `REPOSITORY` or `ORGANIZATION`, provide complete URLs in `criteriaValues`. For example, `https://github.com/my-org/my-repo` or `https://github.com/my-org`.\n\n**Limitations**\n\n- The maximum CSV payload size is 10 MiB, and the maximum number of rows is the tenant application limit.\n- Applications created by the import get `creationType: Import`. Updating an existing application does not change its `creationType`.\n- Only rows that create applications count toward the tenant application limit; updates do not.\n- The `warnings.rows` field lists up to 20 ranges; additional ranges are summarized as `and N more`.\n- Asset selection must use `selectionType: filter`. Manual asset ID selection is not supported for CSV imports.\n- The `errors` array returns a maximum of five validation errors per response. Use `errorCount` to determine the total number of validation errors.\n- File-level errors, such as incorrect header structures or exceeded quota, display with `row: -1`.\n\n**Response behavior**\n\nThis endpoint always returns an HTTP `200 OK` status code, regardless of whether the import succeeds or fails.\n\nCheck the `status` field in the response body to determine the import outcome:\n\n- `success`: All rows passed validation and were queued for asynchronous processing. Rows skipped before processing are listed in the `warnings` array. During background processing, rows that would create an application are dropped if their `criteriaValues` do not match existing assets; these rows are not listed in the response. Imported applications and updates might not be visible in the tenant until background processing is complete.\n- `failed`: One or more rows failed validation. No applications were created or updated.\n\n**Import Warnings** \n\nThe following warnings can occur during CSV validation.\n\n- **`DUPLICATE_ROW_IN_FILE`**\n  - **Trigger:** The row has the same name and asset selection as an earlier row in the file.\n  - **Result:** The later row is ignored; the first row is processed.\n  - **Resolution:** Remove the duplicate row.\n- **`PARTIAL_DUPLICATE_IN_FILE`**\n  - **Trigger:** The row has the same name or asset selection as an earlier row, but not both.\n  - **Result:** The later row is ignored.\n  - **Resolution:** Use a unique name and asset selection for each application in the file.\n- **`PARTIAL_KEY_CONFLICT`**\n  - **Trigger:** The row matches an existing application by name or asset selection, but not both, or the values match different applications.\n  - **Result:** The row is ignored.\n  - **Resolution:** To update an application, use its existing name and asset selection. To create an application, use a name and asset selection that do not already exist in the tenant.\n- **`NO_CHANGES`**\n  - **Trigger:** The row matches an existing application with identical details.\n  - **Result:** The row is ignored.\n  - **Resolution:** No action is required.\n\n**Troubleshooting import errors**\n\nThe following errors can occur during CSV validation.\n\n- **`PAYLOAD_TOO_LARGE`** (Batch, `row: -1`)\n  - **Trigger:** The CSV file exceeds the 10 MiB payload limit.\n  - **Resolution:** Split the payload into smaller files under 10 MiB.\n- **`TOO_MANY_ROWS`** (Batch, `row: -1`)\n  - **Trigger:** The CSV file contains more data rows than the tenant's application limit.\n  - **Resolution:** Split the payload into smaller files that stay within the tenant's application limit, or contact support to request a quota increase.\n- **`REQUIRED_FIELD_MISSING`** (Row, `row: N`)\n  - **Trigger:** The `name` field is blank.\n  - **Resolution:** Enter an application name in the specified row.\n- **`INVALID_ENUM`** (Row, `row: N`)\n  - **Trigger:** A field contains a value that is not supported for the field's enumeration (for example, criticality, status, or type).\n  - **Resolution:** Replace the value with a supported value, such as `Critical`, `ACTIVE`, or `SAAS`.\n- **`INVALID_URL`** (Row, `row: N`)\n  - **Trigger:** A `criteriaValues` entry is not a valid URL when `filterType` is `REPOSITORY` or `ORGANIZATION`.\n  - **Resolution:** Enter a complete `http://` or `https://` URL.\n- **`INVALID_CRITERIA_VALUE`** (Row, `row: N`)\n  - **Trigger:** `criteriaValues` is empty, contains an empty value, or contains a value that is not in the expected format for the filter type.\n  - **Resolution:** Correct the criteria values in the specified row.\n- **`INVALID_COMBINATION`** (Row, `row: N`)\n  - **Trigger:** The `section`, `filterType`, and `provider` values are not a valid combination.\n  - **Resolution:** Use a `filterType` and `provider` that are supported for the selected `section`.\n- **`TOO_MANY_TAGS`** (Row, `row: N`)\n  - **Trigger:** The tags column contains more than seven tags. Each `key:value` pair counts as one tag.\n  - **Resolution:** Reduce the number of tags to seven or fewer.\n- **`QUOTA_EXCEEDED`** (Batch, `row: -1`)\n  - **Trigger:** Importing the file would cause the tenant to exceed its application limit.\n  - **Resolution:** Delete unused applications from the tenant or contact support to request a quota increase.\n- **`INVALID_CSV_HEADERS`** (Batch, `row: -1`)\n  - **Trigger:** The header row does not exactly match the template columns and column order.\n  - **Resolution:** Download the latest CSV template using `GET /application/csv-template` endpoint.\n- **`INVALID_TAG_FORMAT`** (Row, `row: N`)\n  - **Trigger:** A value in the `tags` column cannot be parsed.\n  - **Resolution:** Format each tag as `key:value` and separate multiple tags with `|`."
components:
  schemas:
    ImportApplicationsResponse:
      type: object
      additionalProperties: false
      description: Bulk import result, including overall status, row-level validation errors, skipped-row warnings, and the number of rows submitted for creation or update.
      properties:
        status:
          "$ref": "#/components/schemas/ImportStatus"
        errors:
          type: array
          description: Row-level validation errors (only the first 5 are reported).
          items:
            "$ref": "#/components/schemas/ImportRowError"
        errorCount:
          type: number
          format: double
          description: Total number of validation errors detected across all rows.
        warnings:
          type: array
          description: Warning details for rows skipped during the import. Each entry represents a warning code and lists all rows affected by that warning. Up to four warning entries are returned
          items:
            "$ref": "#/components/schemas/ImportRowsWarning"
        warningCount:
          type: number
          format: double
          description: Total number of rows skipped with a warning.
        rowsToProcessCount:
          type: number
          format: double
          description: Number of rows submitted to the background job for creation or update. The number of applications created can be lower because rows with criteria values that do not match existing assets are not created.
    ImportStatus:
      enum:
      - success
      - failed
      type: string
      description: The status of the request execution.
    ImportRowError:
      type: object
      additionalProperties: false
      description: An array of row-level validation errors. Returns up to five errors. An empty array indicates no errors.
      properties:
        row:
          type: number
          format: double
          description: The 1-based CSV row number where the error occurred. Global or file-level errors use -1.
        code:
          type: string
          description: A machine-readable error code describing the failure type.
        message:
          type: string
          description: Human-readable error message.
    ImportRowsWarning:
      type: object
      additionalProperties: false
      properties:
        code:
          "$ref": "#/components/schemas/ImportWarningCode"
        rows:
          type: string
          description: Affected CSV data rows, where 1 is the first row after the header. Consecutive rows are merged into ranges, for example, 2-4, 9. Up to 20 ranges are listed, followed by `and N more` when additional ranges exist.
        message:
          type: string
          description: Human-readable error message.
      description: An array of row-level validation warnings.
    ImportWarningCode:
      enum:
      - DUPLICATE_ROW_IN_FILE
      - PARTIAL_DUPLICATE_IN_FILE
      - PARTIAL_KEY_CONFLICT
      - NO_CHANGES
      type: string
      description: Indicates the reason the rows were skipped.
    CsvImportRequest:
      type: object
      additionalProperties: false
      description: Body for bulk CSV import. Pass the `CSVcontent` as a JSON string field.
      required:
      - csvContent
      properties:
        csvContent:
          type: string
          description: The full CSV content encoded as a UTF-8 string.
        fileName:
          type: string
          description: "**Optional.** The original file name, used for logging and traceability. This field does not affect processing."
```
