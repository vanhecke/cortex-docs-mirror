# Models

Path: Cortex Cloud APIs > Issues APIs > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/issues-apis/models
API version: Cortex Cloud
## The Issue object

```yaml
components:
  schemas:
    Issue:
      type: object
      description: Issue object returned by the search endpoint. Fields correspond to the PUBLIC_FIELDS_GET_ISSUE list in the codebase.
      properties:
        _insert_time:
          type: integer
          format: int64
          description: Issue creation timestamp in epoch milliseconds.
          nullable: true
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
          description: Issue domain. Default domains listed below; custom domains may also be configured per tenant.
          enum:
          - Security
          - Health
          - Hunting
          - IT
          - Posture
        detection.method:
          type: string
          description: Detection source or method that created the issue.
          enum:
          - TRAPS
          - MAGNIFIER
          - ANALYTICS_BIOC
          - FW
          - BIOC
          - IOC
          - THREAT_INTELLIGENCE
          - MTH
          - CORRELATION
          - PRISMA_CLOUD
          - PRISMA_CLOUD_COMPUTE
          - XPANSE
          - IOT
          - CREATE_ALERT_PUBLIC_API
          - HEALTH
          - EMAIL_ATTACHMENT
          - ATTACK_PATH
          - POSTURE_POLICY
          - CAS_DRIFT_SCANNER
          - CLOUD_NETWORK_ANALYZER
          - CAS_IAC_SCANNER
          - CAS_SECRET_SCANNER
          - CAS_CI_CD_RISK_SCANNER
          - CLI_SCANNER
          - CIEM_SCANNER
          - API_TRAFFIC_MONITOR
          - API_POSTURE_SCANNER
          - AGENTLESS_DISK_SCANNER
          - KUBERNETES_SCANNER
          - COMPUTE_POLICY
          - CSPM_SCANNER
          - CAS_CVE_SCANNER
          - CAS_LICENSE_SCANNER
          - SECRETS_SCANNER
          - CAS_SAST_SCANNER
          - DATA_POLICY
          - CAS_OPERATIONAL_RISK_SCANNER
          - VULNERABILITY_POLICY
          - AISPM_RULE_ENGINE
          - DLP
          - MIRRORING
          - AURL
          - USER_REPORTED_PHISHING
          - GRAPH_ENGINE
        detection.rule_id:
          type: string
        category:
          type: string
          description: Issue category classification.
          enum:
          - CONFIGURATION
          - VULNERABILITY
          - MALWARE
          - IDENTITY
          - NETWORK
          - DATA_LOSS
          - COMPLIANCE
          - RUNTIME
          - SECRETS
          - IAC
          - CI_CD_RISKS
          - DRIFT
          - API_SECURITY
          - POSTURE
          - COMPUTE
          - LICENSE
          - OPERATIONAL_RISK
          - AI_SECURITY
        findings:
          type: array
          items:
            type: string
        asset_ids:
          type: array
          items:
            type: string
        asset_names:
          type: array
          items:
            type: string
        asset_group_ids:
          type: array
          items:
            type: integer
        asset_group_names:
          type: array
          items:
            type: string
          description: Names of the asset groups the issue's assets belong to, derived from asset_group_ids. A group that has been deleted is returned as '<name> (deleted)'. Group IDs with no matching group are omitted.
        asset_classes:
          type: array
          items:
            type: string
            enum:
            - Compute
            - Data
            - Network
            - Identity
            - Security
            - Management
            - Application
            - IoT
            - Other
        asset_categories:
          type: array
          items:
            type: string
            enum:
            - Storage Bucket
            - Virtual Machine
            - Database Instance
            - Container
            - Serverless Function
            - Load Balancer
            - Firewall
            - VPN Gateway
            - IAM Role
            - IAM User
            - IAM Group
            - IAM Policy
            - Service Account
            - Kubernetes Cluster
            - Kubernetes Pod
            - Kubernetes Node
            - Network Interface
            - Subnet
            - VPC
            - Security Group
            - DNS Zone
            - Certificate
            - Key Vault
            - Disk
            - Snapshot
            - Image
            - Queue
            - Topic
            - API Gateway
            - CDN
            - Other
        asset_regions:
          type: array
          items:
            type: string
          description: 'Cloud regions where the assets are located. Values depend on the cloud provider (e.g., AWS: us-east-1, Azure: eastus, GCP: us-central1).'
        asset_providers:
          type: array
          items:
            type: string
            enum:
            - AWS
            - Azure
            - GCP
            - Oracle Cloud
            - IBM Cloud
            - Alibaba Cloud
            - Other
        asset_accounts:
          type: array
          items:
            type: string
        asset_types:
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
        id:
          type: integer
          description: Internal numeric ID of the issue.
        last_update_timestamp:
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
        status.progress:
          type: string
          description: Current status of the issue. Built-in values are 'New', 'In Progress', and 'Resolved'. Additional custom statuses may be configured per tenant.
          enum:
          - New
          - In Progress
          - Resolved
        status.resolution_reason:
          type: string
          description: Resolution reason for resolved issues. Null when issue is not resolved. Built-in values are listed below. Additional values may be available depending on tenant configuration.
          enum:
          - RESOLVED_THREAT_HANDLED
          - RESOLVED_KNOWN_ISSUE
          - RESOLVED_DUPLICATE
          - RESOLVED_FALSE_POSITIVE
          - RESOLVED_OTHER
          - RESOLVED_TRUE_POSITIVE
          - RESOLVED_SECURITY_TESTING
          - RESOLVED_RISK_ACCEPTED
          - RESOLVED_FIXED
          - RESOLVED_DISMISSED
          - RESOLVED_AUTO_RESOLVE
          nullable: true
        status.resolution_comment:
          type: string
          description: Free-text comment provided when resolving the issue. Null when the issue is not resolved or no comment was provided.
        severity:
          type: string
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        resolution_status_modified_ts:
          type: integer
          format: int64
          description: Epoch timestamp in milliseconds when the resolution status was last modified.
        case_ids:
          type: array
          items:
            type: integer
          description: List of case IDs this issue is associated with.
        initial_evidence:
          type: string
          description: Initial evidence that triggered the issue.
        is_excepted:
          type: boolean
          description: Indicates if the issue has an active exception.
        exception_ids:
          type: array
          items:
            type: string
          description: List of exception IDs applied to this issue.
          nullable: true
        exception_expiration:
          type: integer
          format: int64
          description: Epoch timestamp in milliseconds when the exception expires.
          nullable: true
        agentic_response_status:
          type: string
          description: Status of the agentic response for this issue.
          nullable: true
        agentic_assistant_id:
          type: string
          description: ID of the agentic assistant handling this issue.
          nullable: true
        agentic_response_conversation_id:
          type: string
          description: Conversation ID for the agentic response.
          nullable: true
        action_status:
          type: string
          description: Current action status of the issue.
        asset_external_provider_ids:
          type: array
          items:
            type: string
          description: List of external provider IDs for assets associated with the issue.
        asset_cloud_account_names:
          type: array
          items:
            type: string
          description: List of cloud account names for assets associated with the issue.
        normalized_fields:
          "$ref": "#/components/schemas/NormalizedFields"
        custom_fields:
          type: object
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


## Parts

- [Part 2](models--02-the-normalizedfields-object.md)
- [Part 3](models--03-the-createissue-object.md)
