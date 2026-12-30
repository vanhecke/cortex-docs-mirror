# Models

Path: Cortex Cloud APIs > Issues APIs > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/issues-apis/models
Part: 2 of 3
## The NormalizedFields object

```yaml
components:
  schemas:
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

## The IssueException object

```yaml
components:
  schemas:
    IssueException:
      type: object
      description: Full issue exception object as returned by the public API
      properties:
        exception_id:
          type: integer
          nullable: true
          description: Auto-incremented exception ID
        external_exception_id:
          type: string
          nullable: true
          description: External tracking ID
        name:
          type: string
          description: Exception name
        status:
          type: string
          enum:
          - APPROVED
          - DISABLED
          - EXPIRED
          - NO_DECISION_MADE
          - PENDING_DECISION
          - REJECTED
          - SELF_APPROVED
          description: Exception status
        rule:
          type: string
          description: JSON-encoded filter rule
        pretty_rule:
          type: string
          nullable: true
          description: Human-readable representation of the rule
        justification_text:
          type: string
          description: Justification text
        justification_category:
          type: string
          enum:
          - COMPENSATING_CONTROL
          - PLANNED_REMEDIATION
          - RISK_ACCEPTED
          - VENDOR_DEPENDENCY
          nullable: true
          description: Justification category
        approval_justification:
          type: string
          nullable: true
          description: Approval decision justification
        requestor_name:
          type: string
          description: Name of the user who requested the exception
        requestor_email:
          type: string
          description: Email of the user who requested the exception
        approver_email:
          type: string
          nullable: true
          description: Email of the assigned approver
        approver_name:
          type: string
          nullable: true
          description: Name of the assigned approver
        created_ts:
          type: string
          format: date-time
          nullable: true
          description: Creation timestamp
        modified_ts:
          type: string
          format: date-time
          nullable: true
          description: Last modification timestamp
        approval_ts:
          type: string
          format: date-time
          nullable: true
          description: Approval decision timestamp
        expiration_ts:
          type: string
          format: date-time
          description: Exception expiration timestamp
        impacted_issues_count:
          type: integer
          description: Number of issues impacted by this exception
        backward_scan_status:
          type: string
          enum:
          - COMPLETED
          - FAILED
          - IN_PROGRESS
          - PENDING
          nullable: true
          description: Status of backward scan
        backward_scan_ts:
          type: string
          format: date-time
          nullable: true
          description: Timestamp of the last backward scan
        reversion_scan_status:
          type: string
          enum:
          - COMPLETED
          - FAILED
          - IN_PROGRESS
          - PENDING
          nullable: true
          description: Reversion scan status
        reversion_scan_ts:
          type: string
          format: date-time
          nullable: true
          description: Timestamp of the last reversion scan
```

## The CreateIssueException object

```yaml
components:
  schemas:
    CreateIssueException:
      type: object
      description: Request data for creating a new issue exception.
      required:
      - name
      - rule
      - justification_text
      - justification_category
      - approver_email
      - expiration_ts
      properties:
        name:
          type: string
          description: Human-readable name for the exception
        external_exception_id:
          type: string
          nullable: true
          description: Optional external tracking ID for the exception
        rule:
          type: string
          description: JSON-encoded filter rule defining which issues this exception applies to. Uses the standard Cortex filter format with `AND`/`OR` structure. The value of each `SEARCH_FIELD` must be one of the supported field names — see [Issue exception supported fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/issues-apis/issues-papi-tables#supported-fields-for-issue-exception-filters) for the complete list.
        justification_text:
          type: string
          description: Free-text justification explaining why this exception is needed
        justification_category:
          type: string
          enum:
          - COMPENSATING_CONTROL
          - PLANNED_REMEDIATION
          - RISK_ACCEPTED
          - VENDOR_DEPENDENCY
          description: Category of justification for the exception
        approval_justification:
          type: string
          description: Free-text justification explaining why this exception is approved or rejected
        approver_email:
          type: string
          description: Email of the designated approver. Required when the tenant has approval workflow enabled. Must match a registered approver.
        expiration_ts:
          type: string
          format: date-time
          description: Expiration date/time for the exception. Accepts ISO 8601 date-time or date-only format. Date-only values are normalized to end-of-day UTC (23:59:59).
```

