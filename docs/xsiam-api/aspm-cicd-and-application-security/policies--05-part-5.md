# Policies

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Policies
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/policies
Part: 5 of 10
```yaml
security: []
paths:
  "/public_api/appsec/v1/policies":
    post:
      tags:
      - Policies
      summary: Create an AppSec policy
      description: "Creates a new Application Security policy.\n\nAn application security policy defines how a system responds to application security threats. Each policy consists of **Conditions**, **Scope**, **Triggers**, and **Actions**. \n\n**Triggers** determine the execution context, such as a Pull Request, CI pipeline, registry scan, or periodic code scan, while **Actions** are executed only when both the **Condition** and **Scope** criteria are met. \n\n**Actions** can include generating a remediation issue for detection or actively blocking threats within the PR or CI workflow. \n\n> **Note:** To block threats in the CI workflow, you must integrate the Cortex CLI into your pipeline.\n\nFor the fields you can use in `conditions` and `scope`, see the [Supported Condition Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) and [Supported Scope Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) tables.\n\n**Required role**: Any role with AppSec Policies (`app_sec_policies_edit`) set to **Edit**.\n\n**Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.\n\n#### Limitations\n\nBe aware of the following limitations when creating policies:\n\n##### Trigger and Action Constraints by Finding Type\n\n1. **Code & Image scanners Finding Types** (for example, `IAC_MISCONFIGURATION`, `SECRETS`, `VULNERABILITY`, `LICENSES`, `OPERATIONAL_RISK`, `CODE_WEAKNESS`, `MALWARE`, `MALICIOUS_PACKAGE`, `IMAGE_MISCONFIGURATIONS`, and `DAST` (Dynamic Application Testing))\n\n   * For **scope filters**, only the following parameters are supported:\n     * Asset Type\n     * Provider\n     * Business Application Names\n     * Application Business Criticality\n     * Application Business Owner\n     * Application Business Unit\n     * Asset Id\n     * Tags\n     * Image Names\n     * Source Branch\n     * Repository Name\n     * Repository Id\n     * Is Public Repository\n     * Has Deployed Assets\n     * Has Internet-exposed deployed assets\n     * Has deployed assets with Access to sensitive data\n     * Has deployed assets with privileged capabilities\n     * Repository labels\n     * Image Architecture\n     * Organization URL\n   * The `category` parameter only supports `Application`, `Container Image` and `Repository` values.     \n   * Setting the `overrideIssueSeverity` parameter is mandatory when `ciImage` or `imageRegistry` actions are enabled.\n\n2. **CI/CD Risks Finding Type** (`CICD_RISKS` and `ATTESTATION`)\n\n   * Only the Code **Periodic Scan** trigger is supported.\n   * Only the **reportIssue** action is available.\n   * For **conditions**, the `category` parameter supports only the following values:\n     * Category\n     * Application\n     * Azure Repos User\n     * Bitbucket DataCenter User\n     * Bitbucket User\n     * GitHub Enterprise User\n     * GitHub User\n     * GitLab Self-Managed User\n     * GitLab User\n     * CI/CD Instance\n     * CI/CD Pipeline\n     * VCS Organization\n   * For **scope filters**, only the following parameters are supported:\n     * Category\n     * Asset Type\n     * Provider\n     * Tags\n     * Business Application Names\n     * Asset Id\n     * Application Business Criticality\n     * Application Business Owner\n     * CI/CD Instance Name\n     * CI/CD Instance Id\n     * CI/CD Pipeline Name\n     * CI/CD Pipeline Id\n     * VCS Collaborator Name\n     * VCS Collaborator Email\n     * VCS Collaborator MFA Enabled\n     * VCS Collaborator Last Observed\n     * VCS Organization Name\n     * Repository Name\n     * Repository Id\n     * Is Public Repository\n   \n3. **Drift Finding Type** (`DRIFT`)\n\n   * Only the Code **Periodic Scan** trigger is supported.\n   * Only the **reportIssue** action is available.\n   * For **conditions**, the `category` parameter only supports `Application` and `Repository` values.\n   * For **scope filters**, only the following parameters are supported:\n     * Category\n     * Provider\n     * Business Application Names\n     * Application Business Criticality\n     * Application Business Owner\n     * Application Business Unit\n     * Asset Id\n     * Cloud Account\n     * Cloud Region\n     * Repository Name\n     * Repository Id\n     * Is Public Repository\n     * Has Deployed Assets\n     * Has Internet-exposed deployed assets\n     * Has deployed assets with Access to sensitive data\n     * Has deployed assets with privileged capabilities\n\n##### General Policy Constraints\n1. **Third-Party Integration Data**\n\n   * For ingested data from third-party integrations:\n\n     * Only the **periodic** scan trigger is supported, along with the `ingestedData` action that must be explicitly configured.\n\n\n2. **Multiple Finding Types in Conditions**\n\n   * When selecting multiple `Finding Type` values within a single condition, only common filters across those types are available.\n   * To use filters specific to a `Finding Type`, add another condition group that is separated by the **OR** operator.\n\n3. **Condition and Scope Depth**\n\n   * The UI supports up to **2 levels** of depth for conditions and scope.\n   * The API allows up to **10 levels** of depth for more complex policy configurations.\n\n4. **Scope vs. Asset Groups**\n\n   * You must define either a **scope** (detailed asset filters) or specify **assetGroupIds**, but **not** both in the same policy.\n   * If both fields are defined (contain values), then only the **assetGroupIds** will be applied and the **scope** will be ignored.\n\n5. **Empty Results during Configuration**\n\n   * `Conditions` and `scope` filters may return **empty results** during policy configuration.\n   * Policies can still be saved for future use. \n   * Once the policies are active, they will evaluate the conditions and trigger defined actions if matching results are found.\n"
      operationId: CreatePolicy
      parameters:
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
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/CreateRequest"
      responses:
        '204':
          description: No Content. The policy was created. The response has no body.
        '401':
          description: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
        '422':
          description: 'Unprocessable Entity. The request body failed validation or breaks a policy rule (for example, a duplicate name or no enabled trigger). If `exceptionIds` contains an ID that cannot be linked, the response lists the reason for each ID: `rejected`: the exception isn''t approved yet (it''s pending approval) or it was rejected.'
          content:
            application/json:
              schema:
                oneOf:
                - "$ref": "#/components/schemas/ErrorResponse"
                - "$ref": "#/components/schemas/ValidationErrorResponse"
components:
  schemas:
    CreateRequest:
      type: object
      title: CreateRequest
      description: "Define the Application Security policy. \n\n**Notes:** \n- The `policyType` field is auto-assigned by the API based on the `Finding Type` in conditions, it is not set in the request body.\n- The `conditions` and `scope` fields are required. The `scope` can be set to `{}` for global scope.\""
      additionalProperties: false
      required:
      - conditions
      - name
      - scope
      - triggers
      properties:
        conditions:
          "$ref": "#/components/schemas/PolicyCondition"
        description:
          type: string
          description: A brief description of the AppSec policy's purpose.
        name:
          type: string
          description: A unique name for the AppSec policy.
        scope:
          "$ref": "#/components/schemas/PolicyScope"
        triggers:
          "$ref": "#/components/schemas/AppsecPolicyTriggersandActions"
        enabled:
          type: boolean
          description: Whether the policy is enabled upon creation.
        assetGroupIds:
          type: array
          description: "A list of asset group IDs that the policy should apply to. If the list is empty, the policy applies globally, unless other scope conditions are defined.\r\n**Note** : Cannot be used with the `scope` parameter."
          items:
            type: number
            format: double
        onlyApplyToAiScanner:
          type: boolean
          description: When `true`, the policy matches only findings from the AI Code Security (LLM) scanner.
        suggestionId:
          type: string
          description: Unique identifier for the suggested policy to link this policy to.
        userSbac:
          type: array
          description: Asset group IDs representing the user's scoped-based access control (SBAC) permissions at the time the policy is created. Controls which asset groups the policy applies to based on the creator's access. When empty, the policy applies to all user scoped asset groups.
          items:
            type: number
            format: double
        exceptionIds:
          items:
            type: string
          type: array
          description: 'IDs of the policy exceptions bound to this policy. Omit to leave the bindings unchanged, send an empty array to remove all bindings, or send a list to replace the current bindings. Requires the policy exception edit permission. Only `APPROVED`, non-expired exceptions bound in `SPECIFIC` mode can be linked. Any other ID returns `422`, with the reason for each ID: `notFound`, `rejected` (the exception isn''t approved yet (it''s pending approval) or it was rejected), `expired` or `globalMode`.'
    PolicyCondition:
      type: object
      title: PolicyCondition
      description: "Defines the specific criteria (conditions) that will trigger the policy. You can combine multiple conditions to create complex rules for when the policy should be applied. If you combine multiple `Finding Type` values using `OR`, only the common fields across those types will be valid.\n\n**Note:** \n* When used in `AND`, all conditions within this array must be met. \n* When used in `OR`, at least one condition within this array must be met.\n* Selecting `Finding Type` determines which condition fields you can configure. Each `Finding Type` supports a specific set of condition fields. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table."
      additionalProperties: false
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the field the condition filter should match. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
          anyOf:
          - type: boolean
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    ConditionOperators:
      type: string
      enum:
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      - CONTAINS
      - CONTAINS_IN_LIST
      - EQ
      - GT
      - GTE
      - IN
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - LTE
      - LT
      - NCONTAINS
      - NEQ
      - NIN
      - NOT_CONTAINS_IN_LIST
      - RANGE
      - RELATIVE_TIMESTAMP
      - STARTS_WITH
      - WILDCARD
      - WILDCARD_NOT
      - withinGracePeriod
      title: ConditionOperators
      description: Condition operator for this filter.
    CortexCondition:
      type: object
      title: CortexCondition
      description: 'Condition or scope filter for the policy. '
      additionalProperties: false
      properties:
        SEARCH_FIELD:
          type: string
          description: Field the condition filter matches.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
          anyOf:
          - type: boolean
          - "$ref": "#/components/schemas/ConditionValue"
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    ConditionValue:
      properties:
        from:
          type: number
          format: double
          description: The lower bound of a range query.
        to:
          type: number
          format: double
          description: The upper bound of a range query.
        key:
          type: string
          description: The key for key-value pair matching.
        value:
          type: string
          description: The value for key-value pair matching.
      type: object
      additionalProperties: false
      description: A structured condition value used for range queries or key-value pair matching.
    PolicyScope:
      type: object
      title: PolicyScope
      description: "Defines the type of assets to be evaluated by the policy (the scope). You can combine multiple conditions to create complex rules for when the policy should be applied.\n\n**Note:** \n* When used in `AND`, all conditions within this array must be met. \n* When used in `OR`, at least one condition within this array must be met.\n* Cannot be used if `assetGroupIds` are set.\n\nFor the list of available scope fields, see the [Supported Scope Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table."
      additionalProperties: false
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the field the matching criteria filter should match. To see which fields are allowed for each type, see the [Supported Scope Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
          anyOf:
          - type: boolean
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    AppsecPolicyTriggersandActions:
      title: AppsecPolicyTriggersandActions
      type: object
      description: Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
      required:
      - cicd
      - ciImage
      - ide
      - imageRegistry
      - periodic
      - pr
      - preReceive
      properties:
        cicd:
          type: object
          description: Configuration for the CI Code  trigger. If `true`, the policy is evaluated on CI/CD pipeline events.
          minProperties: 1
          maxProperties: 3
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - blockCicd
              - reportCicd
              - reportIssue
              properties:
                blockCicd:
                  type: boolean
                  description: Indicates if triggering the policy should block the CI/CD pipeline.
                reportCicd:
                  type: boolean
                  description: Indicates if triggering the policy should soft fail the CI/CD pipeline in the platform.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the CI Code Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              enum:
              - Critical
              - High
              - Medium
              - Low
              nullable: true
        ciImage:
          type: object
          description: Configuration for the CI image trigger. If `true`, the policy is evaluated during CI image scans.
          required:
          - actions
          - isEnabled
          - overrideIssueSeverity
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - blockCicd
              - reportCicd
              - reportIssue
              properties:
                blockCicd:
                  type: boolean
                  description: Indicates if triggering the policy should block the CI image.
                reportCicd:
                  type: boolean
                  description: Indicates if triggering the policy should soft fail the CI image in the platform.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the CI Image Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
              nullable: true
        ide:
          type: object
          description: Configuration for the IDE Scan trigger. If `true`, the policy is evaluated during scans inside the developer IDE while code is being written, providing early feedback.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: Actions to take when the policy is triggered in the IDE. All actions are required.
              required:
              - reportIde
              properties:
                reportIde:
                  type: boolean
                  description: Indicates if triggering the policy should show an informative report in the IDE.
            isEnabled:
              type: boolean
              description: Indicates whether the IDE Scan trigger is enabled.
        imageRegistry:
          type: object
          description: Configuration for the image registry trigger. If `true`, the policy is evaluated during registry image scans.
          required:
          - actions
          - isEnabled
          - overrideIssueSeverity
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - reportIssue
              properties:
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the Registry Image Scan trigger is enabled.
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
              nullable: true
        periodic:
          type: object
          minProperties: 1
          maxProperties: 3
          description: Configuration for the periodic code scan (scheduled) trigger. If `true`, the policy is evaluated.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              minProperties: 1
              maxProperties: 2
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - reportIssue
              properties:
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              default: true
              description: Indicates whether the Periodic Scan trigger is enabled.
            overrideIssueSeverity:
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              enum:
              - Critical
              - High
              - Medium
              - Low
              nullable: true
        pr:
          type: object
          description: Configuration for the pull request (PR) trigger. If `true`, the policy is evaluated on Pull Request (PR) events
          minProperties: 1
          maxProperties: 3
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: 'Actions to take when the policy detects its target risk and the policy is triggered. '
              required:
              - blockPr
              - reportIssue
              - reportPrComment
              properties:
                blockPr:
                  type: boolean
                  description: Indicates if triggering the policy should block the pull request.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
                reportPrComment:
                  type: boolean
                  description: Indicates if triggering the policy should create comments on the pull request.
            isEnabled:
              type: boolean
              description: Indicates whether the PR Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              nullable: true
        preReceive:
          type: object
          description: Configuration for the pre-receive trigger. If `true`, the policy is evaluated on the pre-receive hook before changes are accepted into the repository. Supported only for Secrets findings.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: 'Actions to take when the policy detects its target risk and the policy is triggered. '
              required:
              - blockPreReceive
              - reportPreReceive
              properties:
                blockPreReceive:
                  type: boolean
                  description: Indicates if triggering the policy should block the push at the Git pre-receive hook.
                reportPreReceive:
                  type: boolean
                  description: Indicates if triggering the policy should show an informative report at the Git pre-receive hook without blocking the push.
            isEnabled:
              type: boolean
              description: Indicates whether the pre-receive trigger is enabled.
              default: true
    ErrorResponse:
      type: object
      required:
      - errorCode
      - message
      properties:
        errorCode:
          type: string
          description: Error type, for example `BadParamsError`, `ForbiddenError`, `NotFoundError` or `ConflictError`.
          not:
            enum:
            - ValidateError
            - PolicyExceptionValidationError
        message:
          type: string
          description: Description of the error.
      description: Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
      additionalProperties: false
    ValidationErrorResponse:
      type: object
      required:
      - errorCode
      - message
      - details
      properties:
        errorCode:
          type: string
          enum:
          - ValidateError
          description: Always `ValidateError`.
        message:
          type: string
          description: Always `Validation Failed`.
        details:
          type: object
          additionalProperties:
            type: object
            properties:
              message:
                type: string
              value: {}
          description: The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
      description: Error returned when the request does not match the schema.
      additionalProperties: false
```
