# Models

Path: Cortex AgentiX APIs > Cortex Agentix > Models
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/cortex-agentix/models
Part: 3 of 3
## The Issue object

```yaml
components:
  schemas:
    Issue:
      type: object
      properties:
        _insert_time:
          type: string
          format: date-time
        owner:
          type: string
        external_id:
          type: string
        name:
          type: string
        description:
          type: string
        observation_time:
          type: integer
          format: int64
        domain:
          type: string
        detection_method:
          type: string
        detection_rule_id:
          type: string
        category:
          type: string
        finding_ids:
          type: array
          items:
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
        issue_id:
          type: integer
        last_modified:
          type: integer
          format: int64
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
        status:
          type: string
          enum:
          - New
          - In Progress
          - Resolved
        status_resolution_reason:
          type: string
          enum:
          - RESOLVED_KNOWN_ISSUE
          - RESOLVED_DUPLICATE
          - RESOLVED_FALSE_POSITIVE
          - RESOLVED_OTHER
          - RESOLVED_TRUE_POSITIVE
          - RESOLVED_SECURITY_TESTING
          - RESOLVED_FIXED
          - RESOLVED_DISMISSED
        status_resolution_comment:
          type: string
        severity:
          type: string
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        resolution_time:
          type: integer
          format: int64
        normalized_fields:
          "$ref": "#/components/schemas/NormalizedFields"
        custom_fields:
          type: object
    NormalizedFields:
      type: object
      properties:
        xdm.source.location.country:
          type: string
        xdm.source.ipv4:
          type: string
        xdm.source.host.ipv4_addresses:
          type: array
          items:
            type: string
        xdm.source.identity.username:
          type: string
        xdm.source.process.causality_id:
          type: string
        xdm.source.process.command_line:
          type: string
        xdm.source.process.executable.filename:
          type: string
        xdm.source.process.name:
          type: string
        xdm.source.process.executable.path:
          type: string
        xdm.source.process.executable.sha256:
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
          type: string
        xdm.target.file.filename:
          type: string
        xdm.target.module.filename:
          type: string
        xdm.target.file.sha256:
          type: string
        xdm.target.module.sha256:
          type: string
        xdm.target.process.command_line:
          type: string
        xdm.target.process.executable.sha256:
          type: string
        xdm.target.process.executable.signature_status:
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
          type: string
        xdm.target.process.name:
          type: string
        xdm.target.agent.identifier:
          type: string
        xdm.target.registry.value:
          type: string
        xdm.target.registry.data:
          type: string
        xdm.target.registry.key:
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

## The UpdateIssue object

```yaml
components:
  schemas:
    UpdateIssue:
      type: object
      properties:
        severity:
          type: string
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
          enum:
          - RESOLVED_KNOWN_ISSUE
          - RESOLVED_DUPLICATE
          - RESOLVED_FALSE_POSITIVE
          - RESOLVED_OTHER
          - RESOLVED_TRUE_POSITIVE
          - RESOLVED_SECURITY_TESTING
          - RESOLVED_FIXED
          - RESOLVED_DISMISSED
        status_resolution_comment:
          type: string
      required:
      - severity
      - status
```

## The Case object

```yaml
components:
  schemas:
    Case:
      type: object
      properties:
        case_id:
          type: string
          description: Unique identifier for the case
        creation_time:
          type: string
          description: Timestamp of case creation
          format: date-time
        owner:
          type: string
          description: Owner of the case
        case_domain:
          type: string
          description: Domain associated with the case
        auto_resolve_case:
          type: boolean
          description: Indicates if the case is auto-resolved
        custom_fields:
          type: object
          description: Custom fields for additional metadata
        status_progress:
          type: string
          enum:
          - NEW
          - UNDER_INVESTIGATION
          - RESOLVED
        resolve_reason:
          type: string
          enum:
          - RESOLVED_KNOWN_ISSUE
          - RESOLVED_DUPLICATE
          - RESOLVED_FALSE_POSITIVE
          - RESOLVED_OTHER
          - RESOLVED_TRUE_POSITIVE
          - RESOLVED_SECURITY_TESTING
          - RESOLVED_FIXED
          - RESOLVED_DISMISSED
        resolve_comment:
          type: string
        last_modified:
          type: integer
          description: Timestamp of last modification
          format: int64
        score:
          type: integer
          description: Score assigned to the case
          format: int32
        severity:
          type: string
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        description:
          type: string
          description: Detailed description of the case
        scoring_type:
          type: string
          description: Scoring type applied to the case
        assigned_to:
          type: string
          description: ID of the assigned user
        assigned_to_name:
          type: string
          description: Name of the assigned user
        is_cloud:
          type: boolean
          description: Indicates if the case is cloud-based
        is_automated:
          type: boolean
          description: Indicates if the case is automated
        issues:
          type: array
          items:
            type: string
            description: Unique identifier for the issue
        assets:
          type: array
          items:
            type: string
            description: Unique identifier for the asset
        artifacts:
          type: array
          items:
            type: string
            description: Unique identifier for the artifact
```

## The UpdateCase object

```yaml
components:
  schemas:
    UpdateCase:
      type: object
      properties:
        status_progress:
          type: string
          enum:
          - NEW
          - UNDER_INVESTIGATION
          - RESOLVED
        resolve_reason:
          type: string
          enum:
          - RESOLVED_KNOWN_ISSUE
          - RESOLVED_DUPLICATE
          - RESOLVED_FALSE_POSITIVE
          - RESOLVED_OTHER
          - RESOLVED_TRUE_POSITIVE
          - RESOLVED_SECURITY_TESTING
          - RESOLVED_FIXED
          - RESOLVED_DISMISSED
        resolve_comment:
          type: string
      required:
      - status_progress
```

## The CaseArtifact object

```yaml
components:
  schemas:
    CaseArtifact:
      type: object
      properties:
        case_id:
          type: integer
          description: Case ID for which the artifacts are fetched
        network_artifacts:
          type: object
          properties:
            DATA:
              type: array
              items:
                "$ref": "#/components/schemas/Artifact"
            TOTAL_COUNT:
              type: integer
        file_artifacts:
          type: object
          properties:
            DATA:
              type: array
              items:
                "$ref": "#/components/schemas/Artifact"
            TOTAL_COUNT:
              type: integer
    Artifact:
      type: object
      properties:
        artifact_id:
          type: string
          description: Unique identifier for the artifact
        file_name:
          type: string
          description: File name for the artifact
        file_sha256:
          type: string
          description: File sha256 for the artifact
        file_signature_status:
          type: string
          description: File signature for the artifact
        file_wildfire_verdict:
          type: string
          description: File wildfire verdict for the artifact
        is_malicous:
          type: boolean
          description: Indicates if the artifact is malicous
        is_manual:
          type: boolean
          description: Indicates if the artifact is manual
        is_process:
          type: boolean
          description: Indicates if the artifact is related_to_process
        low_confidence:
          type: boolean
          description: Indicates the artifact confidence
        type:
          type: string
          description: Type of the artifact
```

## The Artifact object

```yaml
components:
  schemas:
    Artifact:
      type: object
      properties:
        artifact_id:
          type: string
          description: Unique identifier for the artifact
        file_name:
          type: string
          description: File name for the artifact
        file_sha256:
          type: string
          description: File sha256 for the artifact
        file_signature_status:
          type: string
          description: File signature for the artifact
        file_wildfire_verdict:
          type: string
          description: File wildfire verdict for the artifact
        is_malicous:
          type: boolean
          description: Indicates if the artifact is malicous
        is_manual:
          type: boolean
          description: Indicates if the artifact is manual
        is_process:
          type: boolean
          description: Indicates if the artifact is related_to_process
        low_confidence:
          type: boolean
          description: Indicates the artifact confidence
        type:
          type: string
          description: Type of the artifact
```
