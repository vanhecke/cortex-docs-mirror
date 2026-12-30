# Models

Path: Cortex Cloud APIs > Issues APIs > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/issues-apis/models
Part: 3 of 3
## The CreateIssue object

```yaml
components:
  schemas:
    CreateIssue:
      type: object
      properties:
        owner:
          type: string
        name:
          type: string
        description:
          type: string
        observation_time:
          type: integer
          format: int64
        issue_domain:
          type: string
          description: 'Issue domain. Note: The create request uses `issue_domain` as the field name, while the search response returns this value as `domain`.'
        category:
          type: string
        asset_ids:
          type: array
          items:
            type: string
        mitre_tactics:
          type: array
          items:
            type: string
        mitre_techniques:
          type: array
          items:
            type: string
        type:
          type: string
        remediation:
          type: string
        extended_description:
          type: string
        impact:
          type: string
        initial_evidence:
          type: string
        tags:
          type: array
          items:
            type: string
        is_excluded:
          type: boolean
        is_starred:
          type: boolean
        assigned_to:
          type: string
        assigned_to_pretty:
          type: string
        severity:
          type: string
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        normalized_fields:
          "$ref": "#/components/schemas/NormalizedFields"
        custom_fields:
          type: object
      required:
      - name
      - description
      - observation_time
      - issue_domain
      - category
      - severity
    NormalizedFields:
      type: object
      properties:
        xdm.source.location.country:
          type: array
          items:
            type: string
        xdm.source.ipv4:
          type: array
          items:
            type: string
        xdm.source.host.ipv4_addresses:
          type: array
          items:
            type: string
        xdm.source.identity.username:
          type: array
          items:
            type: string
        xdm.source.process.causality_id:
          type: array
          items:
            type: string
        xdm.source.process.command_line:
          type: array
          items:
            type: string
        xdm.source.process.executable.filename:
          type: string
        xdm.source.process.name:
          type: array
          items:
            type: string
        xdm.source.process.executable.path:
          type: array
          items:
            type: string
        xdm.source.process.executable.sha256:
          type: array
          items:
            type: string
        xdm.source.host.hostname:
          type: string
        xdm.source.host.os_family:
          type: string
        xdm.source.agent.identifier:
          type: string
        xdm.source.agent.installation_id:
          type: string
        xdm.source.host.fqdn:
          type: string
        xdm.source.process.executable.signature_status:
          type: array
          items:
            type: string
        xdm.target.file.filename:
          type: array
          items:
            type: string
        xdm.target.module.filename:
          type: string
        xdm.target.file.sha256:
          type: array
          items:
            type: string
        xdm.target.module.sha256:
          type: string
        xdm.target.process.command_line:
          type: array
          items:
            type: string
        xdm.target.process.executable.sha256:
          type: array
          items:
            type: string
        xdm.target.process.executable.signature_status:
          type: array
          items:
            type: string
        xdm.target.process.executable.signer:
          type: array
          items:
            type: string
        xdm.target.process.executable.path:
          type: array
          items:
            type: string
        xdm.target.ipv4:
          type: array
          items:
            type: string
        xdm.target.host.ipv4_addresses:
          type: array
          items:
            type: string
        xdm.target.host.ipv6_addresses:
          type: array
          items:
            type: string
        xdm.target.ipv6:
          type: array
          items:
            type: string
        xdm.target.port:
          type: array
          items:
            type: integer
        xdm.target.location.country:
          type: string
        xdm.target.host.hostname:
          type: string
        xdm.target.identity.username:
          type: string
        xdm.target.url:
          type: string
        xdm.target.process.executable.filename:
          type: array
          items:
            type: string
        xdm.target.process.name:
          type: string
        xdm.target.agent.identifier:
          type: string
        xdm.target.registry.value:
          type: array
          items:
            type: string
        xdm.target.registry.data:
          type: array
          items:
            type: string
        xdm.target.registry.key:
          type: array
          items:
            type: string
        xdm.email.attachment.sha256:
          type: string
        xdm.email.attachment.filename:
          type: string
        xdm.email.sender:
          type: string
        xdm.event.type:
          type: string
        xdm.cloud.provider:
          type: string
        xdm.cloud.project:
          type: string
        xdm.cloud.project_id:
          type: string
        xdm.cloud.region:
          type: string
        xdm.cloud.function.id:
          type: string
        xdm.cloud.function.name:
          type: string
        xdm.cloud.function.version:
          type: string
        xdm.cloud.function.request_id:
          type: string
        xdm.cloud.function.runtime:
          type: string
        xdm.observer.unique_identifier:
          type: string
        xdm.observer.type:
          type: string
        xdm.observer.sub_type:
          type: string
        xdm.observer.name:
          type: string
        xdm.vulnerability.cve_id:
          type: string
        xdm.vulnerability.severity:
          type: string
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        xdm.vulnerability.fix_versions:
          type: array
          items:
            type: string
        xdm.vulnerability.cve_risk_factors:
          type: array
          items:
            type: string
        xdm.vulnerability.cvss_score:
          type: number
          format: float
        xdm.vulnerability.cvss_vector:
          type: string
        xdm.software_package.version:
          type: string
        xdm.software_package.purl:
          type: string
        xdm.software_package.layer_id:
          type: string
        xdm.software_package.type:
          type: string
        xdm.software_package.installation_type:
          type: string
        xdm.software_package.package_manager:
          type: string
        xdm.software_package.dependency_type:
          type: string
        xdm.software_package.language:
          type: string
        xdm.malware.verdict:
          type: string
        xdm.malware.virus_total_link:
          type: string
        xdm.malware.layer_id:
          type: string
        xdm.secret.secret_type:
          type: string
        xdm.secret.unique_identifier:
          type: string
        xdm.secret.snippet:
          type: string
        xdm.secret.layer_id:
          type: string
        xdm.file.filename:
          type: string
        xdm.file.path:
          type: array
          items:
            type: string
        xdm.file.sha256:
          type: string
        xdm.file.size:
          type: integer
        xdm.file.last_modified:
          type: integer
        xdm.file.metadata_change_time:
          type: integer
        xdm.file.owner_id:
          type: string
        xdm.file.owner_name:
          type: string
        xdm.file.group_id:
          type: string
        xdm.file.group_name:
          type: string
        xdm.file.permissions.owner:
          type: array
          items:
            type: string
        xdm.file.permissions.group:
          type: array
          items:
            type: string
        xdm.file.permissions.others:
          type: array
          items:
            type: string
        xdm.file.position.start.line:
          type: integer
        xdm.file.position.start.character:
          type: integer
        xdm.file.position.end.line:
          type: integer
        xdm.file.position.end.character:
          type: integer
        xdm.url:
          type: string
        xdm.domain:
          type: string
        xdm.application_protocol:
          type: string
```

## The IssueSchemaField object

```yaml
components:
  schemas:
    IssueSchemaField:
      type: object
      properties:
        field_name:
          type: string
        field_pretty_name:
          type: string
        data_type:
          type: string
```

## The UpdateIssue object

```yaml
components:
  schemas:
    UpdateIssue:
      type: object
      description: At least one of `severity` or `status` must be provided. When setting `status` to `Resolved`, the `status_resolution_reason` field is required.
      properties:
        severity:
          type: string
          description: Severity to set on the issue. Requires the Change Severity (change_case_issue_severity) RBAC permission; otherwise the API returns 403.
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        status:
          type: string
          enum:
          - New
          - In Progress
          - Resolved
        status_resolution_reason:
          type: string
          description: Resolution reason when status is set to 'Resolved'. Required when resolving an issue. Built-in values are listed below. Additional values such as 'Resolved - Risk Accepted', 'Resolved - Fixed', and 'Resolved - Dismissed' may be available depending on tenant licensing. Values are case-insensitive.
          enum:
          - Resolved - Threat Handled
          - Resolved - Known Issue
          - Resolved - Duplicate Issue
          - Resolved - False Positive
          - Resolved - Other
          - Resolved - True Positive
          - Resolved - Security Testing
          - Resolved - Risk Accepted
          - Resolved - Fixed
          - Resolved - Dismissed
        status_resolution_comment:
          type: string
```

## The ExclusionRuleCondition object

```yaml
components:
  schemas:
    ExclusionRuleCondition:
      type: object
      description: |-
        Condition that defines which issues the rule excludes. Build it like a filter in the Issue Exclusions UI.

        **Structure**

        - The top level is an object with one key: `AND` or `OR`.
        - A single condition is an object with exactly three keys: `{"SEARCH_FIELD": <field>, "SEARCH_TYPE": <operator>, "SEARCH_VALUE": <value>}`.
        - `AND` takes a list of conditions and values groups. All of them must match.
        - A values group matches one field against several values. Use `{"OR": [...]}` with `eq` or `contains`, or `{"AND": [...]}` with `neq` or `not_contains`. It needs at least 2 conditions that use the same field and operator, with different values.
        - `OR` takes a list of at least 2 `AND` groups. The rule matches when any `AND` group matches.
        - No other nesting is supported.

        **Supported fields**

        Set `SEARCH_FIELD` to the field name shown in the Cortex UI. Names are not case-sensitive.

        | Field | Type |
        | ----- | ---- |
        | External Id | Text |
        | Name | Text |
        | Description | Text |
        | Detection Rule ID | Text |
        | Category | Text |
        | Resolution Comment | Text |
        | Assignee Email | Text |
        | Insert Time | Timestamp |
        | Issue Domain | Enum |
        | Detection Method | Enum |
        | Status | Enum |
        | Resolution Reason | Enum |
        | Severity | Enum |

        You can also use normalized issue fields, except JSON fields. A normalized field works only if its type is listed in the next table.

        **Operators by field type**

        | Type | `SEARCH_TYPE` | `SEARCH_VALUE` |
        | ---- | ------------- | -------------- |
        | Text | `eq`, `neq`, `contains`, `not_contains` | A string |
        | Enum | `eq`, `neq` | A display value, see below |
        | Boolean | `eq`, `neq` | `true` or `false` |
        | Number | `eq`, `gt`, `gte`, `lt`, `lte` | A number |
        | Timestamp | `range` | `{"from": <epoch ms>, "to": <epoch ms>}`. `from` cannot be later than `to`. |

        For a field that offers a fixed list of values in the Cortex UI, set `SEARCH_VALUE` to the value as the UI shows it, for example `High` for Severity. Values are not case-sensitive. If the value is not valid, the `422` error lists the allowed values.
```
