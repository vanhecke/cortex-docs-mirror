# Applications

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Applications
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/applications
Part: 8 of 9
## Revert asset override action

> Reverts a manual asset override action by its `actionId`. Reverting an action undoes the add or remove operation for all assets affected by that override action. To find the `actionId`, use the value returned by **Add or remove assets** or the `actionId` value from **List override actions**.\
> \
> > #### Required license:\
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/{applicationId}/assets/overrides/{actionId}":
    delete:
      operationId: RevertOverrides
      summary: Revert asset override action
      description: |-
        Reverts a manual asset override action by its `actionId`. Reverting an action undoes the add or remove operation for all assets affected by that override action. To find the `actionId`, use the value returned by **Add or remove assets** or the `actionId` value from **List override actions**.

        > #### Required license:
        >
        > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
      parameters:
      - in: path
        name: applicationId
        required: true
        description: The unique identifier of the application. Use the `id` field from the response of the Get applications endpoint. This value is the SHA-style identifier.
        schema:
          type: string
      - in: path
        name: actionId
        required: true
        description: The unique identifier of the override action to revert. Retrieve this value from the `actionId` field in the response of Add or remove assets or List override actions.
        schema:
          type: string
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      responses:
        '200':
          description: The override action was reverted. The response lists the assets whose override was undone.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/RevertOverridesResponse"
        '404':
          description: The resource was not found. This endpoint returns this error when the specified application does not exist, or when no override action matches the specified action identifier in the application.
          content:
            application/json:
              schema:
                type: object
                properties:
                  errorCode:
                    type: string
                    description: Error code or message
                  message:
                    type: string
                    description: Detailed error message.
      tags:
      - Applications
components:
  schemas:
    RevertOverridesResponse:
      type: object
      description: The result of a revert operation.
      additionalProperties: false
      properties:
        success:
          type: boolean
          description: Indicates whether the revert operation completed successfully.
        reverted:
          type: array
          description: The unique identifiers of the assets whose override was reverted.
          items:
            type: string
```

## Download application import CSV template

> Downloads a ready-to-fill CSV template for the bulk application import endpoint, `POST /public_api/appsec/v1/application/import`.\
> \
> Use the template to ensure that your import file contains the expected columns, column order, and formatting.\
> \
> **CSV format**\
> \
> The CSV columns must appear in the following order:\
> \
> name, description, provider, section, filterType, criteriaValues, businessCriticality, status, type, businessUnit, businessOwners, vpEngOwners, securityChampionOwners, devopsItOwners, notificationLink, ticketingLink, deploymentType, dataClassification, applicationExposure, tags\
> \
> \
> **Field formatting**\
> \
> - **Multiple values**: Use a pipe (`|`) to separate multiple values within a cell. For example: `owner1@example.com|owner2@example.com`.\
> \
> - **Tags**: Use the `key:value` format and separate multiple tags with pipes. For example: `env:production|cost-center:CC-1000`.\
> \
> - **Kubernetes namespaces**: Format `namespace` values as `cluster_name::namespace_name`.\
> \
> - **Resource tags**: When `filterType` is `RESOURCE_TAG`, format `criteriaValues` entries as `key\~!\~value`. For example: `env\~!\~production`.\
> \
> - **Repositories and organizations**: Provide complete URLs for repository and organization values.\
> \
> - **Required fields**: The following columns are required. All other columns are optional and can be left blank.\
>     - `name`\
>     - `provider`   \
>     - `section`\
>     - `filterType`\
>     - `criteriaValues`

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/csv-template":
    get:
      summary: Download application import CSV template
      tags:
      - Applications
      responses:
        '200':
          description: OK.
          content:
            application/json:
              schema:
                type: object
                properties:
                  content:
                    type: string
                    description: The full CSV template as a UTF-8 string, including the header row and 8 example rows covering every supported asset selection criteria type. Use this as the basis for your import file.
      operationId: GetCsvTemplate
      description: "Downloads a ready-to-fill CSV template for the bulk application import endpoint, `POST /public_api/appsec/v1/application/import`.\n\nUse the template to ensure that your import file contains the expected columns, column order, and formatting.\n\n**CSV format**\n\nThe CSV columns must appear in the following order:\n\nname, description, provider, section, filterType, criteriaValues, businessCriticality, status, type, businessUnit, businessOwners, vpEngOwners, securityChampionOwners, devopsItOwners, notificationLink, ticketingLink, deploymentType, dataClassification, applicationExposure, tags\n\n\n**Field formatting**\n\n- **Multiple values**: Use a pipe (`|`) to separate multiple values within a cell. For example: `owner1@example.com|owner2@example.com`.\n\n- **Tags**: Use the `key:value` format and separate multiple tags with pipes. For example: `env:production|cost-center:CC-1000`.\n\n- **Kubernetes namespaces**: Format `namespace` values as `cluster_name::namespace_name`.\n\n- **Resource tags**: When `filterType` is `RESOURCE_TAG`, format `criteriaValues` entries as `key~!~value`. For example: `env~!~production`.\n\n- **Repositories and organizations**: Provide complete URLs for repository and organization values.\n\n- **Required fields**: The following columns are required. All other columns are optional and can be left blank.\n    - `name`\n    - `provider`   \n    - `section`\n    - `filterType`\n    - `criteriaValues`"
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
        name: x-xdr-auth-id
        required: true
        description: "{api_key_id}"
```

## Bulk import applications from CSV

> Creates or updates Business Application assets using CSV content included as a string in the JSON request body.\
> \
> Each CSV row is processed as follows:\
> \
> - Creates a new application if the row describes a new application.\
> - Updates an existing application if the row matches an existing application.\
> - Skips the row with a warning if it cannot be applied.\
> \
> Rows that create or update applications are processed asynchronously by a background job.\
> \
> **How rows are matched to existing applications**\
> \
> Each row is identified by its `name` together with its asset selection (`provider`, `section`, `filterType`, and `criteriaValues`). The order of values in `criteriaValues` does not matter.\
> \
> - If neither the name nor the asset selection exists in the tenant, the row creates a new application.\
> - If both the name and the asset selection match the same existing application, the row updates that application.\
> - In any other case, the row is skipped with a warning. You cannot rename an application or change its asset selection through import.\
> - Deleted applications are not considered existing applications.\
> - When `filterType` is `REPOSITORY`, each URL in `criteriaValues` must exactly match the URL of an existing repository, including letter case and trailing slashes.\
> \
> **Updating existing applications**\
> \
> - Only the fields whose values differ from the stored values are updated. If all values are identical, the row is skipped with the `NO_CHANGES` warning.\
> - Multi-value fields, such as owners, `type`, and `deploymentType`, are compared regardless of value order.\
> - The CSV row replaces the stored values. An empty cell is not ignored:\
>   - An empty `description`, `businessUnit`, `notificationLink`, `ticketingLink`, owner, or `tags` cell clears the stored value.\
>   - An empty `businessCriticality`, `status`, `type`, `deploymentType`, `dataClassification`, or `applicationExposure` cell resets the field to its default value.\
> - To keep the current value of a field, include that value in the row.\
> \
> **Prerequisite**\
> \
> Before importing applications, call the `GET /public_api/appsec/v1/application/csv-template` to download the CSV template. Use the template to ensure that your CSV contains the required columns and follows the expected format.\
> \
> **Required and Optional Fields**\
> \
> - **Required fields**: The following five fields are required because each application requires an identity (`name`) and at least one core asset selection rule (`section`, `provider`, `filterType`, and `criteriaValues`) to anchor the application graph.\
>   - `name`\
>   - `provider`\
>   - `section`\
>   - `filterType`\
>   - `criteriaValues`\
>  \
> - **Optional fields**: The following fields are optional; `description`, `businessCriticality`, `status`, `type`, `businessUnit`, `businessOwners`, `vpEngOwners`, `securityChampionOwners`, `devopsItOwners`, `notificationLink`, `ticketingLink`, `deploymentType`, `dataClassification`, `applicationExposure`, and `tags`.\
>   - You can leave optional fields blank (empty cells between commas). When a value is omitted, the backend applies the corresponding default value: businessCriticality `Medium`, status `ACTIVE`, type `SAAS`, deploymentType `N/A`, dataClassification `UNKNOWN`, and applicationExposure `UNKNOWN`. Other omitted fields are left empty. This applies both to new applications and to updated applications.\
>  \
> **CSV format requirements** \
> \
> Follow these rules when preparing the CSV payload:\
> \
> - Column order must exactly match the template returned by `GET /public_api/appsec/v1/application/csv-template` endpoint.\
> - Use a pipe (`|`) delimiter to separate multiple values within a single cell, such as multiple owners or types.\
> - Tags use `key:value` format. Separate multiple tags with pipes. For example, `env:production|cost-center:secops`.\
> - Kubernetes namespace cells use `cluster::namespace` format. When `filterType` is `K8S_NAMESPACE`, format each `criteriaValues` entry as  `cluster_name::namespace_name`. For example, `prod-us-east-1-eks::ingress-nginx`. This ensures that namespaces are uniquely identified across clusters.\
> - When `filterType` is `RESOURCE_TAG`, format each `criteriaValues` entry as `key\~!\~value`. For example, `env\~!\~production`.\
> - When `filterType` is `REPOSITORY` or `ORGANIZATION`, provide complete URLs in `criteriaValues`. For example, `https://github.com/my-org/my-repo` or `https://github.com/my-org`.\
> \
> **Limitations**\
> \
> - The maximum CSV payload size is 10 MiB, and the maximum number of rows is the tenant application limit.\
> - Applications created by the import get `creationType: Import`. Updating an existing application does not change its `creationType`.\
> - Only rows that create applications count toward the tenant application limit; updates do not.\
> - The `warnings.rows` field lists up to 20 ranges; additional ranges are summarized as `and N more`.\
> - Asset selection must use `selectionType: filter`. Manual asset ID selection is not supported for CSV imports.\
> - The `errors` array returns a maximum of five validation errors per response. Use `errorCount` to determine the total number of validation errors.\
> - File-level errors, such as incorrect header structures or exceeded quota, display with `row: -1`.\
> \
> **Response behavior**\
> \
> This endpoint always returns an HTTP `200 OK` status code, regardless of whether the import succeeds or fails.\
> \
> Check the `status` field in the response body to determine the import outcome:\
> \
> - `success`: All rows passed validation and were queued for asynchronous processing. Rows skipped before processing are listed in the `warnings` array. During background processing, rows that would create an application are dropped if their `criteriaValues` do not match existing assets; these rows are not listed in the response. Imported applications and updates might not be visible in the tenant until background processing is complete.\
> - `failed`: One or more rows failed validation. No applications were created or updated.\
> \
> **Import Warnings** \
> \
> The following warnings can occur during CSV validation.\
> \
> - **`DUPLICATE_ROW_IN_FILE`**\
>   - **Trigger:** The row has the same name and asset selection as an earlier row in the file.\
>   - **Result:** The later row is ignored; the first row is processed.\
>   - **Resolution:** Remove the duplicate row.\
> - **`PARTIAL_DUPLICATE_IN_FILE`**\
>   - **Trigger:** The row has the same name or asset selection as an earlier row, but not both.\
>   - **Result:** The later row is ignored.\
>   - **Resolution:** Use a unique name and asset selection for each application in the file.\
> - **`PARTIAL_KEY_CONFLICT`**\
>   - **Trigger:** The row matches an existing application by name or asset selection, but not both, or the values match different applications.\
>   - **Result:** The row is ignored.\
>   - **Resolution:** To update an application, use its existing name and asset selection. To create an application, use a name and asset selection that do not already exist in the tenant.\
> - **`NO_CHANGES`**\
>   - **Trigger:** The row matches an existing application with identical details.\
>   - **Result:** The row is ignored.\
>   - **Resolution:** No action is required.\
> \
> **Troubleshooting import errors**\
> \
> The following errors can occur during CSV validation.\
> \
> - **`PAYLOAD_TOO_LARGE`** (Batch, `row: -1`)\
>   - **Trigger:** The CSV file exceeds the 10 MiB payload limit.\
>   - **Resolution:** Split the payload into smaller files under 10 MiB.\
> - **`TOO_MANY_ROWS`** (Batch, `row: -1`)\
>   - **Trigger:** The CSV file contains more data rows than the tenant's application limit.\
>   - **Resolution:** Split the payload into smaller files that stay within the tenant's application limit, or contact support to request a quota increase.\
> - **`REQUIRED_FIELD_MISSING`** (Row, `row: N`)\
>   - **Trigger:** The `name` field is blank.\
>   - **Resolution:** Enter an application name in the specified row.\
> - **`INVALID_ENUM`** (Row, `row: N`)\
>   - **Trigger:** A field contains a value that is not supported for the field's enumeration (for example, criticality, status, or type).\
>   - **Resolution:** Replace the value with a supported value, such as `Critical`, `ACTIVE`, or `SAAS`.\
> - **`INVALID_URL`** (Row, `row: N`)\
>   - **Trigger:** A `criteriaValues` entry is not a valid URL when `filterType` is `REPOSITORY` or `ORGANIZATION`.\
>   - **Resolution:** Enter a complete `http://` or `https://` URL.\
> - **`INVALID_CRITERIA_VALUE`** (Row, `row: N`)\
>   - **Trigger:** `criteriaValues` is empty, contains an empty value, or contains a value that is not in the expected format for the filter type.\
>   - **Resolution:** Correct the criteria values in the specified row.\
> - **`INVALID_COMBINATION`** (Row, `row: N`)\
>   - **Trigger:** The `section`, `filterType`, and `provider` values are not a valid combination.\
>   - **Resolution:** Use a `filterType` and `provider` that are supported for the selected `section`.\
> - **`TOO_MANY_TAGS`** (Row, `row: N`)\
>   - **Trigger:** The tags column contains more than seven tags. Each `key:value` pair counts as one tag.\
>   - **Resolution:** Reduce the number of tags to seven or fewer.\
> - **`QUOTA_EXCEEDED`** (Batch, `row: -1`)\
>   - **Trigger:** Importing the file would cause the tenant to exceed its application limit.\
>   - **Resolution:** Delete unused applications from the tenant or contact support to request a quota increase.\
> - **`INVALID_CSV_HEADERS`** (Batch, `row: -1`)\
>   - **Trigger:** The header row does not exactly match the template columns and column order.\
>   - **Resolution:** Download the latest CSV template using `GET /application/csv-template` endpoint.\
> - **`INVALID_TAG_FORMAT`** (Row, `row: N`)\
>   - **Trigger:** A value in the `tags` column cannot be parsed.\
>   - **Resolution:** Format each tag as `key:value` and separate multiple tags with `|`.

