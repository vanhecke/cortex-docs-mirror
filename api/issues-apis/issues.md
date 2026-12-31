# Issues
Applies to: XSIAM
Other versions: AGENTIX `../cortex-agentix/issues.md`; CLOUD `issues~cloud.md`; XDR `issues~xdr.md`
src: xsiam-api/issues-apis/issues

Issues APIs to retrieve, search, create, and update issues, including their schema, severity, status, exceptions, and resolution metadata.

## Create a new issue

> This endpoint allows users to create a new issue by providing the necessary details. \
> \*\*Users can only create one issue at a time.\*\*\
> \- The request must include the following required fields:\
>   \- \`name\`\
>   \- \`description\`\
>   \- \`observation\_time\`\
>   \- \`issue\_domain\`\
>   \- \`category\`\
>   \- \`severity\`\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue` (createIssue)
This endpoint allows users to create a new issue by providing the necessary details. **Users can only create one issue at a time.** - The request must include the following required fields: - `name` - `description` - `observation_time` - `issue_domain` - `category` - `severity` **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object)
  - `issue` (`CreateIssue`)
Responses:
- 202: Issue created successfully
  - `detection_method` (string)
  - `external_id` (string)
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `CreateIssue` (object)
  - `asset_ids` (array of string)
  - `assigned_to` (string)
  - `assigned_to_pretty` (string)
  - `category` (string, required)
  - `custom_fields` (object)
  - `description` (string, required)
  - `extended_description` (string)
  - `impact` (string)
  - `initial_evidence` (string)
  - `is_excluded` (boolean)
  - `is_starred` (boolean)
  - `issue_domain` (string, required): Issue domain. Note: The create request uses `issue_domain` as the field name, while the search response returns this value as `domain`.
  - `mitre_tactics` (array of string)
  - `mitre_techniques` (array of string)
  - `name` (string, required)
  - `normalized_fields` (`NormalizedFields`)
  - `observation_time` (integer int64, required)
  - `owner` (string)
  - `remediation` (string)
  - `severity` (string, required, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)
  - `tags` (array of string)
  - `type` (string)
- `NormalizedFields` (object)
  - `xdm.application_protocol` (string)
  - `xdm.cloud.function.id` (string)
  - `xdm.cloud.function.name` (string)
  - `xdm.cloud.function.request_id` (string)
  - `xdm.cloud.function.runtime` (string)
  - `xdm.cloud.function.version` (string)
  - `xdm.cloud.project` (string)
  - `xdm.cloud.project_id` (string)
  - `xdm.cloud.provider` (string)
  - `xdm.cloud.region` (string)
  - `xdm.domain` (string)
  - `xdm.email.attachment.filename` (string)
  - `xdm.email.attachment.sha256` (string)
  - `xdm.email.sender` (string)
  - `xdm.event.type` (string)
  - `xdm.file.filename` (string)
  - `xdm.file.group_id` (string)
  - `xdm.file.group_name` (string)
  - `xdm.file.last_modified` (integer)
  - `xdm.file.metadata_change_time` (integer)
  - `xdm.file.owner_id` (string)
  - `xdm.file.owner_name` (string)
  - `xdm.file.path` (array of string)
  - `xdm.file.permissions.group` (array of string)
  - `xdm.file.permissions.others` (array of string)
  - `xdm.file.permissions.owner` (array of string)
  - `xdm.file.position.end.character` (integer)
  - `xdm.file.position.end.line` (integer)
  - `xdm.file.position.start.character` (integer)
  - `xdm.file.position.start.line` (integer)
  - `xdm.file.sha256` (string)
  - `xdm.file.size` (integer)
  - `xdm.malware.layer_id` (string)
  - `xdm.malware.verdict` (string)
  - `xdm.malware.virus_total_link` (string)
  - `xdm.observer.name` (string)
  - `xdm.observer.sub_type` (string)
  - `xdm.observer.type` (string)
  - `xdm.observer.unique_identifier` (string)
  - `xdm.secret.layer_id` (string)
  - `xdm.secret.secret_type` (string)
  - `xdm.secret.snippet` (string)
  - `xdm.secret.unique_identifier` (string)
  - `xdm.software_package.dependency_type` (string)
  - `xdm.software_package.installation_type` (string)
  - `xdm.software_package.language` (string)
  - `xdm.software_package.layer_id` (string)
  - `xdm.software_package.package_manager` (string)
  - `xdm.software_package.purl` (string)
  - `xdm.software_package.type` (string)
  - `xdm.software_package.version` (string)
  - `xdm.source.agent.identifier` (string)
  - `xdm.source.agent.installation_id` (string)
  - `xdm.source.host.fqdn` (string)
  - `xdm.source.host.hostname` (string)
  - `xdm.source.host.ipv4_addresses` (array of string)
  - `xdm.source.host.os_family` (string)
  - `xdm.source.identity.username` (array of string)
  - `xdm.source.ipv4` (array of string)
  - `xdm.source.location.country` (array of string)
  - `xdm.source.process.causality_id` (array of string)
  - `xdm.source.process.command_line` (array of string)
  - `xdm.source.process.executable.filename` (string)
  - `xdm.source.process.executable.path` (array of string)
  - `xdm.source.process.executable.sha256` (array of string)
  - `xdm.source.process.executable.signature_status` (array of string)
  - `xdm.source.process.name` (array of string)
  - `xdm.target.agent.identifier` (string)
  - `xdm.target.file.filename` (array of string)
  - `xdm.target.file.sha256` (array of string)
  - `xdm.target.host.hostname` (string)
  - `xdm.target.host.ipv4_addresses` (array of string)
  - `xdm.target.host.ipv6_addresses` (array of string)
  - `xdm.target.identity.username` (string)
  - `xdm.target.ipv4` (array of string)
  - `xdm.target.ipv6` (array of string)
  - `xdm.target.location.country` (string)
  - `xdm.target.module.filename` (string)
  - `xdm.target.module.sha256` (string)
  - `xdm.target.port` (array of integer)
  - `xdm.target.process.command_line` (array of string)
  - `xdm.target.process.executable.filename` (array of string)
  - `xdm.target.process.executable.path` (array of string)
  - `xdm.target.process.executable.sha256` (array of string)
  - `xdm.target.process.executable.signature_status` (array of string)
  - `xdm.target.process.executable.signer` (array of string)
  - `xdm.target.process.name` (string)
  - `xdm.target.registry.data` (array of string)
  - `xdm.target.registry.key` (array of string)
  - `xdm.target.registry.value` (array of string)
  - `xdm.target.url` (string)
  - `xdm.url` (string)
  - `xdm.vulnerability.cve_id` (string)
  - `xdm.vulnerability.cve_risk_factors` (array of string)
  - `xdm.vulnerability.cvss_score` (number float)
  - `xdm.vulnerability.cvss_vector` (string)
  - `xdm.vulnerability.fix_versions` (array of string)
  - `xdm.vulnerability.severity` (string, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)

## Retrieve issues based on filters

> This endpoint retrieves a list of issues that match the specified filter criteria. It supports filtering, sorting, and pagination.\
> \
> \### Supported Filter Fields & Values\
> \
> See the \[Supported Filter Fields & Values]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/issues-apis/issues-papi-tables#supported-fields-for-issue-exception-filters) for more details.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue/search` (getIssues)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object)
  - `filters` (array of object)
    - `field` (string, enum: id, external_id, detection.method, issue_domain, severity, _insert_time, last_modified, status.progress, assigned_to, assigned_to_pretty, observation_time, category, detection.rule_id, asset_ids, asset_names, asset_classes, asset_group_ids, asset_categories, asset_regions, asset_providers, asset_accounts, asset_types, asset_external_provider_ids, asset_cloud_account_names, xdm.compliance.standard_id, xdm.compliance.category_id, xdm.compliance.control_id, xdm.policy_id, asset_group_names, asset_tags, xdm.resolution_sla, xdm.resolution_timer): Specifies the field to filter issues by. See the endpoint description above for allowed values per field. Note: `xdm.resolution_sla` and `xdm.resolution_timer` are only available when the Resolution SLA feature is enabled for the tenant.
    - `operator` (string, enum: in, gte, lte, gt, lt): Comparison operator to use with the filter. Note: `gte` and `lte` are only valid for time-based fields (`_insert_time`, `last_modified`, `observation_time`). `gt` and `lt` are only valid for resolution SLA/Timer fields (`xdm.resolution_sla`, `xdm.resolution_timer`), where the value is a human-readable duration string such as '1d 23h 1m'. All other fields support `in`.
    - `value` (): Value(s) for filtering the issues. Allowed values depend on the selected field: - **severity**: `INFO`, `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` - **status.progress**: `New`, `In Progress`, `Resolved` - **issue_domain**: `Security`, `Health`, `Hunting`, `IT`, `Posture` (custom domains may also be configured) - **detection.method**: `XDR Agent`, `XDR Analytics`, `PAN NGFW`, `XDR BIOC`, `XDR IOC`, `Threat Intelligence`, `XDR Managed Threat Hunting`, `XDR Analytics BIOC`, `Correlation`, `Prisma Cloud`, `Prisma Cloud Compute`, `ASM`, `IoT Security`, `Custom Issue`, `Health`, `SaaS Attachments`, `Attack Path`, `Posture Policy`, `CAS Drift Scanner`, `Cloud Network Analyzer`, `IaC Scanner`, `CAS Secret Scanner`, `CI/CD Risks`, `CLI Scanner`, `CIEM Scanner`, `API Traffic Monitor`, `API Posture Scanner`, `Agentless Disk Scanner`, `Kubernetes Scanner`, `Compute Policy`, `CSPM Scanner`, `CAS CVE Scanner`, `CAS License Scanner`, `Secrets Scanner`, `SAST Scanner`, `Data Policy`, `Package Operational Risk`, `Vulnerability Policy`, `AI Security Posture`, `DLP`, `MIRRORING`, `AURL`, `User Reported Phishing`, `Graph Engine` - **category**: `CONFIGURATION`, `VULNERABILITY`, `MALWARE`, `IDENTITY`, `NETWORK`, `DATA_LOSS`, `COMPLIANCE`, `RUNTIME`, `SECRETS`, `IAC`, `CI_CD_RISKS`, `DRIFT`, `API_SECURITY`, `POSTURE`, `COMPUTE`, `LICENSE`, `OPERATIONAL_RISK`, `AI_SECURITY` - **asset_classes**: `Compute`, `Data`, `Network`, `Identity`, `Security`, `Management`, `Application`, `Other` - **asset_categories**: `Storage Bucket`, `Virtual Machine`, `Database Instance`, `Container`, `Serverless Function`, `Load Balancer`, `Firewall`, `VPN Gateway`, `IAM Role`, `IAM User`, `IAM Group`, `IAM Policy`, `Service Account`, `Kubernetes Cluster`, `Kubernetes Pod`, `Kubernetes Node`, `Network Interface`, `Subnet`, `VPC`, `Security Group`, `DNS Zone`, `Certificate`, `Key Vault`, `Disk`, `Snapshot`, `Image`, `Queue`, `Topic`, `API Gateway`, `CDN`, `Other` - **asset_providers**: `AWS`, `Azure`, `GCP`, `Oracle Cloud`, `IBM Cloud`, `Alibaba Cloud`, `Other` - **_insert_time, last_modified, observation_time**: Epoch timestamp in milliseconds (integer) - **id**: Integer issue ID - **external_id, detection.rule_id, assigned_to, assigned_to_pretty, asset_ids, asset_names, asset_accounts, asset_regions, asset_types, asset_group_ids, asset_external_provider_ids, asset_cloud_account_names**: Free-text string values - **xdm.compliance.standard_id, xdm.compliance.category_id, xdm.compliance.control_id**: Compliance framework identifiers (string) - **xdm.policy_id**: Policy identifier (string) - **asset_group_names**: Asset group names (string) - **asset_tags**: Asset tag values (string) - **xdm.resolution_sla, xdm.resolution_timer**: Duration string in the form `Xd Yh Zm` (for example `1d 23h 1m`). Use with `gt` or `lt`. A leading `-` is accepted for negative durations. Hours and minutes accept at most two digits.
      - oneOf:
        - (array of integer)
        - (array of string)
        - (integer)
        - (string)
      - (): Value(s) for filtering the issues. Allowed values depend on the selected field: - **severity**: `INFO`, `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` - **status.progress**: `New`, `In Progress`, `Resolved` - **issue_domain**: `Security`, `Health`, `Hunting`, `IT`, `Posture` (custom domains may also be configured) - **detection.method**: `XDR Agent`, `XDR Analytics`, `PAN NGFW`, `XDR BIOC`, `XDR IOC`, `Threat Intelligence`, `XDR Managed Threat Hunting`, `XDR Analytics BIOC`, `Correlation`, `Prisma Cloud`, `Prisma Cloud Compute`, `ASM`, `IoT Security`, `Custom Issue`, `Health`, `SaaS Attachments`, `Attack Path`, `Posture Policy`, `CAS Drift Scanner`, `Cloud Network Analyzer`, `IaC Scanner`, `CAS Secret Scanner`, `CI/CD Risks`, `CLI Scanner`, `CIEM Scanner`, `API Traffic Monitor`, `API Posture Scanner`, `Agentless Disk Scanner`, `Kubernetes Scanner`, `Compute Policy`, `CSPM Scanner`, `CAS CVE Scanner`, `CAS License Scanner`, `Secrets Scanner`, `SAST Scanner`, `Data Policy`, `Package Operational Risk`, `Vulnerability Policy`, `AI Security Posture`, `DLP`, `MIRRORING`, `AURL`, `User Reported Phishing`, `Graph Engine` - **category**: `CONFIGURATION`, `VULNERABILITY`, `MALWARE`, `IDENTITY`, `NETWORK`, `DATA_LOSS`, `COMPLIANCE`, `RUNTIME`, `SECRETS`, `IAC`, `CI_CD_RISKS`, `DRIFT`, `API_SECURITY`, `POSTURE`, `COMPUTE`, `LICENSE`, `OPERATIONAL_RISK`, `AI_SECURITY` - **asset_classes**: `Compute`, `Data`, `Network`, `Identity`, `Security`, `Management`, `Application`, `Other` - **asset_categories**: `Storage Bucket`, `Virtual Machine`, `Database Instance`, `Container`, `Serverless Function`, `Load Balancer`, `Firewall`, `VPN Gateway`, `IAM Role`, `IAM User`, `IAM Group`, `IAM Policy`, `Service Account`, `Kubernetes Cluster`, `Kubernetes Pod`, `Kubernetes Node`, `Network Interface`, `Subnet`, `VPC`, `Security Group`, `DNS Zone`, `Certificate`, `Key Vault`, `Disk`, `Snapshot`, `Image`, `Queue`, `Topic`, `API Gateway`, `CDN`, `Other` - **asset_providers**: `AWS`, `Azure`, `GCP`, `Oracle Cloud`, `IBM Cloud`, `Alibaba Cloud`, `Other` - **_insert_time, last_modified, observation_time**: Epoch timestamp in milliseconds (integer) - **id**: Integer issue ID - **external_id, detection.rule_id, assigned_to, assigned_to_pretty, asset_ids, asset_names, asset_accounts, asset_regions, asset_types, asset_group_ids, asset_external_provider_ids, asset_cloud_account_names**: Free-text string values - **xdm.compliance.standard_id, xdm.compliance.category_id, xdm.compliance.control_id**: Compliance framework identifiers (string) - **xdm.policy_id**: Policy identifier (string) - **asset_group_names**: Asset group names (string) - **asset_tags**: Asset tag values (string) - **xdm.resolution_sla, xdm.resolution_timer**: Duration string in the form `Xd Yh Zm` (for example `1d 23h 1m`). Use with `gt` or `lt`. A leading `-` is accepted for negative durations. Hours and minutes accept at most two digits.
  - `include_actions` (boolean, default `false`): When `true`, each issue includes its `actions` array.
  - `include_evidences` (boolean, default `false`): When `true`, each issue includes its `evidences` array.
  - `include_fields` (array of string, default `[]`, items enum: normalized_fields, custom_fields): A list of fields to include in the response. - `normalized_fields`: Includes normalized fields in the response. - `custom_fields`: Includes custom user-defined fields in the response. - By default these fields will not be part of response payload.
  - `search_from` (integer, default `0`): Starting index for pagination.
  - `search_to` (integer, default `100`): Ending index for pagination.
  - `sort` (object)
    - `field` (string, enum: id, severity, observation_time, xdm.resolution_sla, xdm.resolution_timer)
    - `keyword` (string, enum: asc, desc): Sort order (ascending or descending).
Responses:
- 200: Successful response with issues
  - `reply` (object)
    - `DATA` (array of `Issue`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `Issue` (object): Issue object returned by the search endpoint. Fields correspond to the PUBLIC_FIELDS_GET_ISSUE list in the codebase.
  - Issue object returned by the search endpoint. Fields correspond to the PUBLIC_FIELDS_GET_ISSUE list in the codebase.
  - `_insert_time` (integer int64): Issue creation timestamp in epoch milliseconds.
  - `action_status` (string): Current action status of the issue.
  - `agentic_assistant_id` (string): ID of the agentic assistant handling this issue.
  - `agentic_response_conversation_id` (string): Conversation ID for the agentic response.
  - `agentic_response_status` (string): Status of the agentic response for this issue.
  - `asset_accounts` (array of string)
  - `asset_categories` (array of string, items enum: Storage Bucket, Virtual Machine, Database Instance, Container, Serverless Function, Load Balancer, Firewall, VPN Gateway, IAM Role, IAM User, IAM Group, IAM Policy, Service Account, Kubernetes Cluster, Kubernetes Pod, Kubernetes Node, Network Interface, Subnet, VPC, Security Group, DNS Zone, Certificate, Key Vault, Disk, Snapshot, Image, Queue, Topic, API Gateway, CDN, Other)
  - `asset_classes` (array of string, items enum: Compute, Data, Network, Identity, Security, Management, Application, IoT, Other)
  - `asset_cloud_account_names` (array of string): List of cloud account names for assets associated with the issue.
  - `asset_external_provider_ids` (array of string): List of external provider IDs for assets associated with the issue.
  - `asset_group_ids` (array of integer)
  - `asset_group_names` (array of string): Names of the asset groups the issue's assets belong to, derived from asset_group_ids. A group that has been deleted is returned as '<name> (deleted)'. Group IDs with no matching group are omitted.
  - `asset_ids` (array of string)
  - `asset_names` (array of string)
  - `asset_providers` (array of string, items enum: AWS, Azure, GCP, Oracle Cloud, IBM Cloud, Alibaba Cloud, Other)
  - `asset_regions` (array of string): Cloud regions where the assets are located. Values depend on the cloud provider (e.g., AWS: us-east-1, Azure: eastus, GCP: us-central1).
  - `asset_types` (array of string)
  - `assigned_to` (string)
  - `assigned_to_pretty` (string)
  - `case_ids` (array of integer): List of case IDs this issue is associated with.
  - `category` (string, enum: CONFIGURATION, VULNERABILITY, MALWARE, IDENTITY, NETWORK, DATA_LOSS, COMPLIANCE, RUNTIME, SECRETS, IAC, CI_CD_RISKS, DRIFT, API_SECURITY, POSTURE, COMPUTE, LICENSE, OPERATIONAL_RISK, AI_SECURITY): Issue category classification.
  - `custom_fields` (object)
  - `description` (string)
  - `detection.method` (string, enum: TRAPS, MAGNIFIER, ANALYTICS_BIOC, FW, BIOC, IOC, THREAT_INTELLIGENCE, MTH, CORRELATION, PRISMA_CLOUD, PRISMA_CLOUD_COMPUTE, XPANSE, IOT, CREATE_ALERT_PUBLIC_API, HEALTH, EMAIL_ATTACHMENT, ATTACK_PATH, POSTURE_POLICY, CAS_DRIFT_SCANNER, CLOUD_NETWORK_ANALYZER, CAS_IAC_SCANNER, CAS_SECRET_SCANNER, CAS_CI_CD_RISK_SCANNER, CLI_SCANNER, CIEM_SCANNER, API_TRAFFIC_MONITOR, API_POSTURE_SCANNER, AGENTLESS_DISK_SCANNER, KUBERNETES_SCANNER, COMPUTE_POLICY, CSPM_SCANNER, CAS_CVE_SCANNER, CAS_LICENSE_SCANNER, SECRETS_SCANNER, CAS_SAST_SCANNER, DATA_POLICY, CAS_OPERATIONAL_RISK_SCANNER, VULNERABILITY_POLICY, AISPM_RULE_ENGINE, DLP, MIRRORING, AURL, USER_REPORTED_PHISHING, GRAPH_ENGINE): Detection source or method that created the issue.
  - `detection.rule_id` (string)
  - `domain` (string, enum: Security, Health, Hunting, IT, Posture): Issue domain. Default domains listed below; custom domains may also be configured per tenant.
  - `exception_expiration` (integer int64): Epoch timestamp in milliseconds when the exception expires.
  - `exception_ids` (array of string): List of exception IDs applied to this issue.
  - `extended_description` (string)
  - `external_id` (string)
  - `findings` (array of string)
  - `id` (integer): Internal numeric ID of the issue.
  - `impact` (string)
  - `initial_evidence` (string): Initial evidence that triggered the issue.
  - `is_excepted` (boolean): Indicates if the issue has an active exception.
  - `is_excluded` (boolean)
  - `is_starred` (boolean)
  - `last_update_timestamp` (integer int64)
  - `mitre_tactics` (array of string)
  - `mitre_techniques` (array of string)
  - `name` (string)
  - `normalized_fields` (`NormalizedFields`)
  - `observation_time` (integer int64)
  - `remediation` (string)
  - `resolution_status_modified_ts` (integer int64): Epoch timestamp in milliseconds when the resolution status was last modified.
  - `severity` (string, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)
  - `status.progress` (string, enum: New, In Progress, Resolved): Current status of the issue. Built-in values are 'New', 'In Progress', and 'Resolved'. Additional custom statuses may be configured per tenant.
  - `status.resolution_comment` (string): Free-text comment provided when resolving the issue. Null when the issue is not resolved or no comment was provided.
  - `status.resolution_reason` (string, enum: RESOLVED_THREAT_HANDLED, RESOLVED_KNOWN_ISSUE, RESOLVED_DUPLICATE, RESOLVED_FALSE_POSITIVE, RESOLVED_OTHER, RESOLVED_TRUE_POSITIVE, RESOLVED_SECURITY_TESTING, RESOLVED_RISK_ACCEPTED, RESOLVED_FIXED, RESOLVED_DISMISSED, RESOLVED_AUTO_RESOLVE): Resolution reason for resolved issues. Null when issue is not resolved. Built-in values are listed below. Additional values may be available depending on tenant configuration.
  - `tags` (array of string)
  - `type` (string)
- `NormalizedFields` (object)
  - `xdm.application_protocol` (string)
  - `xdm.cloud.function.id` (string)
  - `xdm.cloud.function.name` (string)
  - `xdm.cloud.function.request_id` (string)
  - `xdm.cloud.function.runtime` (string)
  - `xdm.cloud.function.version` (string)
  - `xdm.cloud.project` (string)
  - `xdm.cloud.project_id` (string)
  - `xdm.cloud.provider` (string)
  - `xdm.cloud.region` (string)
  - `xdm.domain` (string)
  - `xdm.email.attachment.filename` (string)
  - `xdm.email.attachment.sha256` (string)
  - `xdm.email.sender` (string)
  - `xdm.event.type` (string)
  - `xdm.file.filename` (string)
  - `xdm.file.group_id` (string)
  - `xdm.file.group_name` (string)
  - `xdm.file.last_modified` (integer)
  - `xdm.file.metadata_change_time` (integer)
  - `xdm.file.owner_id` (string)
  - `xdm.file.owner_name` (string)
  - `xdm.file.path` (array of string)
  - `xdm.file.permissions.group` (array of string)
  - `xdm.file.permissions.others` (array of string)
  - `xdm.file.permissions.owner` (array of string)
  - `xdm.file.position.end.character` (integer)
  - `xdm.file.position.end.line` (integer)
  - `xdm.file.position.start.character` (integer)
  - `xdm.file.position.start.line` (integer)
  - `xdm.file.sha256` (string)
  - `xdm.file.size` (integer)
  - `xdm.malware.layer_id` (string)
  - `xdm.malware.verdict` (string)
  - `xdm.malware.virus_total_link` (string)
  - `xdm.observer.name` (string)
  - `xdm.observer.sub_type` (string)
  - `xdm.observer.type` (string)
  - `xdm.observer.unique_identifier` (string)
  - `xdm.secret.layer_id` (string)
  - `xdm.secret.secret_type` (string)
  - `xdm.secret.snippet` (string)
  - `xdm.secret.unique_identifier` (string)
  - `xdm.software_package.dependency_type` (string)
  - `xdm.software_package.installation_type` (string)
  - `xdm.software_package.language` (string)
  - `xdm.software_package.layer_id` (string)
  - `xdm.software_package.package_manager` (string)
  - `xdm.software_package.purl` (string)
  - `xdm.software_package.type` (string)
  - `xdm.software_package.version` (string)
  - `xdm.source.agent.identifier` (string)
  - `xdm.source.agent.installation_id` (string)
  - `xdm.source.host.fqdn` (string)
  - `xdm.source.host.hostname` (string)
  - `xdm.source.host.ipv4_addresses` (array of string)
  - `xdm.source.host.os_family` (string)
  - `xdm.source.identity.username` (array of string)
  - `xdm.source.ipv4` (array of string)
  - `xdm.source.location.country` (array of string)
  - `xdm.source.process.causality_id` (array of string)
  - `xdm.source.process.command_line` (array of string)
  - `xdm.source.process.executable.filename` (string)
  - `xdm.source.process.executable.path` (array of string)
  - `xdm.source.process.executable.sha256` (array of string)
  - `xdm.source.process.executable.signature_status` (array of string)
  - `xdm.source.process.name` (array of string)
  - `xdm.target.agent.identifier` (string)
  - `xdm.target.file.filename` (array of string)
  - `xdm.target.file.sha256` (array of string)
  - `xdm.target.host.hostname` (string)
  - `xdm.target.host.ipv4_addresses` (array of string)
  - `xdm.target.host.ipv6_addresses` (array of string)
  - `xdm.target.identity.username` (string)
  - `xdm.target.ipv4` (array of string)
  - `xdm.target.ipv6` (array of string)
  - `xdm.target.location.country` (string)
  - `xdm.target.module.filename` (string)
  - `xdm.target.module.sha256` (string)
  - `xdm.target.port` (array of integer)
  - `xdm.target.process.command_line` (array of string)
  - `xdm.target.process.executable.filename` (array of string)
  - `xdm.target.process.executable.path` (array of string)
  - `xdm.target.process.executable.sha256` (array of string)
  - `xdm.target.process.executable.signature_status` (array of string)
  - `xdm.target.process.executable.signer` (array of string)
  - `xdm.target.process.name` (string)
  - `xdm.target.registry.data` (array of string)
  - `xdm.target.registry.key` (array of string)
  - `xdm.target.registry.value` (array of string)
  - `xdm.target.url` (string)
  - `xdm.url` (string)
  - `xdm.vulnerability.cve_id` (string)
  - `xdm.vulnerability.cve_risk_factors` (array of string)
  - `xdm.vulnerability.cvss_score` (number float)
  - `xdm.vulnerability.cvss_vector` (string)
  - `xdm.vulnerability.fix_versions` (array of string)
  - `xdm.vulnerability.severity` (string, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)

## Update existing issue

> Update an existing issue in the system. \*\*Users can only update one issue at a time.\*\*  \
> At least one of the following fields must be provided:  \
>   \- \`severity\`\
>   \- \`status\`\
> \
> When setting \`status\` to \`Resolved\`, the \`status\_resolution\_reason\` field is \*\*required\*\*.\
> \
> Changing \`severity\` requires the \*\*Change Severity\*\* RBAC permission (\`change\_case\_issue\_severity\`). If the caller has a role without this permission, the API returns \`403 Forbidden\` for any request that includes \`severity\`.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue/{issue-id}` (updateIssue)
Update an existing issue in the system. **Users can only update one issue at a time.** At least one of the following fields must be provided: - `severity` - `status` When setting `status` to `Resolved`, the `status_resolution_reason` field is **required**. Changing `severity` requires the **Change Severity** RBAC permission (`change_case_issue_severity`). If the caller has a role without this permission, the API returns `403 Forbidden` for any request that includes `severity`. **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
Path parameters: `issue-id` (integer, required): Numeric ID of the issue to update
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object)
  - `update_data` (`UpdateIssue`)
Responses:
- 204: Issues updated successfully
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 403: Forbidden. The caller lacks the required permission or scope for this action.
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `UpdateIssue` (object): At least one of `severity` or `status` must be provided. When setting `status` to `Resolved`, the `status_resolution_reason` field is required.
  - At least one of `severity` or `status` must be provided. When setting `status` to `Resolved`, the `status_resolution_reason` field is required.
  - `severity` (string, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL): Severity to set on the issue. Requires the Change Severity (change_case_issue_severity) RBAC permission; otherwise the API returns 403.
  - `status` (string, enum: New, In Progress, Resolved)
  - `status_resolution_comment` (string)
  - `status_resolution_reason` (string, enum: Resolved - Threat Handled, Resolved - Known Issue, Resolved - Duplicate Issue, Resolved - False Positive, Resolved - Other, Resolved - True Positive, Resolved - Security Testing, Resolved - Risk Accepted, Resolved - Fixed, Resolved - Dismissed): Resolution reason when status is set to 'Resolved'. Required when resolving an issue. Built-in values are listed below. Additional values such as 'Resolved - Risk Accepted', 'Resolved - Fixed', and 'Resolved - Dismissed' may be available depending on tenant licensing. Values are case-insensitive.

## Retrieve issue schema

> This endpoint retrieves the schema definition for issues, including core fields, normalized fields, and custom fields. Each field includes its name, pretty name, and data type.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue/schema/` (getIssueSchema)
Responses:
- 200: Successful response with issue schema
  - `reply` (object)
    - `DATA` (array of `IssueSchemaField`)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `IssueSchemaField` (object)
  - `data_type` (string)
  - `field_name` (string)
  - `field_pretty_name` (string)

## Create a new issue exception

> This endpoint allows users to create a new issue exception by providing the necessary details.\
> \*\*Users can only create one exception at a time.\*\*\
> \- The request must include the following required fields:\
>   \- \`name\`\
>   \- \`rule\`\
>   \- \`justification\_text\`\
>   \- \`justification\_category\`\
>   \- \`expiration\_ts\`\
>   \- \`approver\_email\`\
> \
> \- Optional fields:\
>   \- \`external\_exception\_id\`\
> \
> If the tenant has approval required enabled, the \`approver\_email\` field is mandatory and the exception will be created with \`Pending Status\` status. Otherwise, the exception is \`Self Approved\` automatically.\
> \
> The \`requestor\_name\` and \`requestor\_email\` fields are automatically populated from the API key context.\
> \
> \*\*Required permission:\*\* \`Exception Management Admin View/Edit\`, \`Exception Approver Admin View/Edit\`\
> \
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.\
> \
> For the complete list of fields you can use as \`SEARCH\_FIELD\` in the \`rule\` parameter, see \[Issue exception supported fields]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/issues-apis/issues-papi-tables#supported-fields-for-issue-exception-filters).

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue_exceptions/` (createIssueException)
This endpoint allows users to create a new issue exception by providing the necessary details. **Users can only create one exception at a time.** - The request must include the following required fields: - `name` - `rule` - `justification_text` - `justification_category` - `expiration_ts` - `approver_email` - Optional fields: - `external_exception_id` If the tenant has approval required enabled, the `approver_email` field is mandatory and the exception will be created with `Pending Status` status. Otherwise, the exception is `Self Approved` automatically. The `requestor_name` and `requestor_email` fields are automatically populated from the API key context. **Required permission:** `Exception Management Admin View/Edit`, `Exception Approver Admin View/Edit` **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus. For the complete list of fields you can use as `SEARCH_FIELD` in the `rule` parameter, see [Issue exception supported fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/issues-apis/issues-papi-tables#supported-fields-for-issue-exception-filters).
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`CreateIssueException`)
Responses:
- 200: Exception created successfully
  - `reply` (object)
    - `exception_id` (integer): ID of the newly created exception
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `CreateIssueException` (object): Request data for creating a new issue exception.
  - Request data for creating a new issue exception.
  - `approval_justification` (string): Free-text justification explaining why this exception is approved or rejected
  - `approver_email` (string, required): Email of the designated approver. Required when the tenant has approval workflow enabled. Must match a registered approver.
  - `expiration_ts` (string date-time, required): Expiration date/time for the exception. Accepts ISO 8601 date-time or date-only format. Date-only values are normalized to end-of-day UTC (23:59:59).
  - `external_exception_id` (string): Optional external tracking ID for the exception
  - `justification_category` (string, required, enum: COMPENSATING_CONTROL, PLANNED_REMEDIATION, RISK_ACCEPTED, VENDOR_DEPENDENCY): Category of justification for the exception
  - `justification_text` (string, required): Free-text justification explaining why this exception is needed
  - `name` (string, required): Human-readable name for the exception
  - `rule` (string, required): JSON-encoded filter rule defining which issues this exception applies to. Uses the standard Cortex filter format with `AND`/`OR` structure. The value of each `SEARCH_FIELD` must be one of the supported field names — see [Issue exception supported fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/issues-apis/issues-papi-tables#supported-fields-for-issue-exception-filters) for the complete list.

## Disable an issue exception

> This endpoint allows users to disable an existing issue exception. This will trigger a reversion scan to restore matching issues that were previously suppressed by this exception. \*\*A disabled exception cannot be reactivated.\*\*\
> \
> \*\*Required permission:\*\* \`Exception Management Admin View/Edit\`, \`Exception Approver Admin View/Edit\`\
> \
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue_exceptions/disable/` (disableIssueException)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object)
  - `exception_id` (integer, required): ID of the issue exception to disable
Responses:
- 200: Exception disabled successfully
  - `reply` (object)
    - `rows_affected` (integer): Number of database rows affected
    - `status` (string): New status of the exception
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

## Retrieve issue exceptions based on filters

> This endpoint retrieves a list of issue exceptions that match the specified filter criteria. It supports filtering along with sorting and pagination. \
> \
> \*\*Required permission:\*\* \`Exception Management Admin View\`, \`Exception Approver Admin View\`\
> \
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue_exceptions/search/` (searchIssueExceptions)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `filters` (object): Filter criteria using AND/OR structure. Each filter condition contains SEARCH_FIELD, SEARCH_TYPE, and SEARCH_VALUE.
    - `SEARCH_FIELD` (string, enum: EXCEPTION_ID, EXTERNAL_EXCEPTION_ID, NAME, STATUS, EXPIRATION_TS, IMPACTED_ISSUES_COUNT, BACKWARD_SCAN_STATUS, JUSTIFICATION_CATEGORY, REQUESTOR_NAME, APPROVER_NAME, CREATED_TS, APPROVAL_TS, JUSTIFICATION_TEXT, APPROVAL_JUSTIFICATION, REQUESTOR_EMAIL, APPROVER_EMAIL): String that identifies the exception field the filter is matching.
    - `SEARCH_TYPE` (string, enum: EQ, NEQ, GTE, LTE, GT, LT, IN, CONTAINS, CONTAINS_NOT): Identifies the comparison operator to use for this filter. The following list shows which operators can be used for each filter field: - **EQ** / **NEQ** - use with all fields - **GTE** / **LTE** / **GT** / **LT** - use with `EXCEPTION_ID`, `EXPIRATION_TS`, `IMPACTED_ISSUES_COUNT`, `CREATED_TS`, `APPROVAL_TS` - **IN** - use with `EXCEPTION_ID`, `STATUS`, `BACKWARD_SCAN_STATUS`, `JUSTIFICATION_CATEGORY` - **CONTAINS** / **CONTAINS_NOT** — use with `EXTERNAL_EXCEPTION_ID`, `NAME`, `REQUESTOR_NAME`, `APPROVER_NAME`, `JUSTIFICATION_TEXT`, `APPROVAL_JUSTIFICATION`, `REQUESTOR_EMAIL`, `APPROVER_EMAIL`
    - `SEARCH_VALUE` (): Value that this filter must match. The contents of this field will differ depending on the field that you specified for this filter: - EXCEPTION_ID — Integer, e.g. `1`, `42` - EXTERNAL_EXCEPTION_ID — String, e.g. `"EXT-001"` - NAME — String, e.g. `"CVE Exception"` - STATUS — String. Values are: `APPROVED`, `DISABLED`, `EXPIRED`, `NO_DECISION_MADE`, `PENDING_DECISION`, `REJECTED`, `SELF_APPROVED` - EXPIRATION_TS — Epoch milliseconds, e.g. `1712448000000` - IMPACTED_ISSUES_COUNT — Integer, e.g. `0`, `10`, `100` - BACKWARD_SCAN_STATUS — String. Values are: `COMPLETED`, `FAILED`, `IN_PROGRESS`, `PENDING` - JUSTIFICATION_CATEGORY — String. Values are: `COMPENSATING_CONTROL`, `PLANNED_REMEDIATION`, `RISK_ACCEPTED`, `VENDOR_DEPENDENCY` - REQUESTOR_NAME — String, e.g. `"John Doe"` - APPROVER_NAME — String, e.g. `"Jane Smith"` - CREATED_TS — Epoch milliseconds, e.g. `1712448000000` - APPROVAL_TS — Epoch milliseconds, e.g. `1712448000000` - JUSTIFICATION_TEXT — String, e.g. `"Risk accepted per policy"` - APPROVAL_JUSTIFICATION — String, e.g. `"Approved by security team"` - REQUESTOR_EMAIL — String, e.g. `"john@example.com"` - APPROVER_EMAIL — String, e.g. `"jane@example.com"`
      - oneOf:
        - (string)
        - (integer)
        - (array of string)
      - (): Value that this filter must match. The contents of this field will differ depending on the field that you specified for this filter: - EXCEPTION_ID — Integer, e.g. `1`, `42` - EXTERNAL_EXCEPTION_ID — String, e.g. `"EXT-001"` - NAME — String, e.g. `"CVE Exception"` - STATUS — String. Values are: `APPROVED`, `DISABLED`, `EXPIRED`, `NO_DECISION_MADE`, `PENDING_DECISION`, `REJECTED`, `SELF_APPROVED` - EXPIRATION_TS — Epoch milliseconds, e.g. `1712448000000` - IMPACTED_ISSUES_COUNT — Integer, e.g. `0`, `10`, `100` - BACKWARD_SCAN_STATUS — String. Values are: `COMPLETED`, `FAILED`, `IN_PROGRESS`, `PENDING` - JUSTIFICATION_CATEGORY — String. Values are: `COMPENSATING_CONTROL`, `PLANNED_REMEDIATION`, `RISK_ACCEPTED`, `VENDOR_DEPENDENCY` - REQUESTOR_NAME — String, e.g. `"John Doe"` - APPROVER_NAME — String, e.g. `"Jane Smith"` - CREATED_TS — Epoch milliseconds, e.g. `1712448000000` - APPROVAL_TS — Epoch milliseconds, e.g. `1712448000000` - JUSTIFICATION_TEXT — String, e.g. `"Risk accepted per policy"` - APPROVAL_JUSTIFICATION — String, e.g. `"Approved by security team"` - REQUESTOR_EMAIL — String, e.g. `"john@example.com"` - APPROVER_EMAIL — String, e.g. `"jane@example.com"`
  - `search_from` (integer, default `0`): Starting index for pagination.
  - `search_to` (integer, default `100`): Ending index for pagination.
  - `sort` (object): Sort configuration
    - `FIELD` (string): Field name to sort by
    - `ORDER` (string, enum: ASC, DESC): Sort direction
Responses:
- 200: Exceptions retrieved successfully
  - `reply` (object)
    - `exceptions` (array of `IssueException`): List of matching exception objects
    - `filter_count` (integer): Number of exceptions matching the applied filters
    - `total_count` (integer): Total number of exceptions (ignoring filters)
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `IssueException` (object): Full issue exception object as returned by the public API
  - Full issue exception object as returned by the public API
  - `approval_justification` (string): Approval decision justification
  - `approval_ts` (string date-time): Approval decision timestamp
  - `approver_email` (string): Email of the assigned approver
  - `approver_name` (string): Name of the assigned approver
  - `backward_scan_status` (string, enum: COMPLETED, FAILED, IN_PROGRESS, PENDING): Status of backward scan
  - `backward_scan_ts` (string date-time): Timestamp of the last backward scan
  - `created_ts` (string date-time): Creation timestamp
  - `exception_id` (integer): Auto-incremented exception ID
  - `expiration_ts` (string date-time): Exception expiration timestamp
  - `external_exception_id` (string): External tracking ID
  - `impacted_issues_count` (integer): Number of issues impacted by this exception
  - `justification_category` (string, enum: COMPENSATING_CONTROL, PLANNED_REMEDIATION, RISK_ACCEPTED, VENDOR_DEPENDENCY): Justification category
  - `justification_text` (string): Justification text
  - `modified_ts` (string date-time): Last modification timestamp
  - `name` (string): Exception name
  - `pretty_rule` (string): Human-readable representation of the rule
  - `requestor_email` (string): Email of the user who requested the exception
  - `requestor_name` (string): Name of the user who requested the exception
  - `reversion_scan_status` (string, enum: COMPLETED, FAILED, IN_PROGRESS, PENDING): Reversion scan status
  - `reversion_scan_ts` (string date-time): Timestamp of the last reversion scan
  - `rule` (string): JSON-encoded filter rule
  - `status` (string, enum: APPROVED, DISABLED, EXPIRED, NO_DECISION_MADE, PENDING_DECISION, REJECTED, SELF_APPROVED): Exception status

## Retrieve issue exclusion rules based on filters

> This endpoint retrieves a list of issue exclusion rules that match the specified filter criteria. It supports filtering, sorting, and pagination.\
> \
> \### Supported filters\
> \
> \| Field | Operator | Value |\
> \| ----- | -------- | ----- |\
> \| \`name\` | \`in\` | Array of strings |\
> \| \`name\` | \`contains\` | A single string |\
> \| \`status\` | \`in\` | Array of strings: \`enabled\`, \`disabled\` |\
> \| \`exclusion\_id\` | \`in\` | Array of integers |\
> \| \`modification\_time\` | \`gte\`, \`lte\` | Integer (epoch milliseconds) |\
> \
> You can sort by \`name\`, \`status\`, \`exclusion\_id\`, or \`modification\_time\`. By default, results are sorted by \`exclusion\_id\` in descending order. The maximum page size is 100 results.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue/exclusion_rules/search/` (searchIssueExclusionRules)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Filter, sort, and pagination options for the exclusion rule search.:
- `request_data` (object, required)
  - `filters` (array of object): List of filter conditions. All conditions must match. See the table above for the supported fields, operators, and values.
    - `field` (string, required, enum: name, status, exclusion_id, modification_time): Field to filter on.
    - `operator` (string, required, enum: in, contains, gte, lte): Comparison operator. Use `in` with `name`, `status`, and `exclusion_id`, `contains` with `name`, and `gte` or `lte` with `modification_time`.
    - `value` (required): Value to match. A string for `contains`, an array of strings for `in` with `name` or `status`, an array of integers for `in` with `exclusion_id`, or an integer (epoch milliseconds) for `gte` and `lte` with `modification_time`.
      - anyOf:
        - (string)
        - (array of string)
        - (array of integer)
        - (integer)
      - (): Value to match. A string for `contains`, an array of strings for `in` with `name` or `status`, an array of integers for `in` with `exclusion_id`, or an integer (epoch milliseconds) for `gte` and `lte` with `modification_time`.
  - `search_from` (integer, minimum 0, default `0`): Starting index for pagination.
  - `search_to` (integer, minimum 1, default `100`): Ending index for pagination. Must be greater than `search_from`. The maximum page size is 100 results.
  - `sort` (object): Sort configuration. By default, results are sorted by `exclusion_id` in descending order.
    - `field` (string, required, enum: name, status, exclusion_id, modification_time): Field to sort by.
    - `keyword` (string, default `desc`, enum: asc, desc): Sort direction.
Responses:
- 200: Exclusion rules retrieved successfully
  - `reply` (object)
    - `data` (array of object): List of matching exclusion rules.
      - `backward_scan_status` (string): Status of the scan that applies the rule to existing issues: `PENDING`, `DONE`, `FAILED`, or `DISABLED`. Can be empty.
      - `comment` (string): Comment on the exclusion rule.
      - `description` (string): Text description of the rule condition.
      - `exclusion_id` (integer): ID of the exclusion rule.
      - `modification_time` (integer): Time the rule was last modified, in epoch milliseconds.
      - `name` (string): Name of the exclusion rule.
      - `status` (string): Status of the exclusion rule: `ENABLED` or `DISABLED`.
      - `user` (string): Full name of the user who last modified the rule.
      - `user_mail` (string): Email address of the user who last modified the rule.
    - `result_count` (integer): Number of exclusion rules returned in this response.
    - `total_count` (integer): Total number of exclusion rules that match the filters.
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 403: Forbidden. The caller lacks the required permission or scope for this action.
  - `error` (string)
- 422: Unprocessable entity. The request body failed validation.
  - `error` (string)
- 500: Internal server error
  - `error` (string)

## Add an issue exclusion rule

> This endpoint creates an issue exclusion rule from a condition on issue fields. Set \`apply\_on\_existing\_issues\` to \`true\` to also exclude the existing issues that match the condition.\
> \
> By default, a tenant can have up to 1,000 exclusion rules. The API returns a \`400\` error when this limit is reached, or when \`apply\_on\_existing\_issues\` is \`true\` and more than 100,000 existing issues match the condition. The API returns a \`403\` error when your scope does not cover the rule, and a \`422\` error when a field in the request is invalid, for example a missing required field, a value of the wrong type, an unknown field, or an invalid \`rule\_condition\`.\
> \
> Adding a rule with the same condition as an existing rule does not fail. A new rule is created.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue/exclusion_rules/add/` (addIssueExclusionRule)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Definition of the exclusion rule to create.:
- `request_data` (object, required)
  - `apply_on_existing_issues` (boolean, default `false`): Whether to also exclude existing issues that match the rule. The request is rejected with a `400` error when more than 100,000 existing issues match.
  - `comment` (string, default ``): Comment on the exclusion rule.
  - `name` (string, required, minLength 1, maxLength 600): Name of the exclusion rule. Cannot be blank.
  - `rule_condition` (`ExclusionRuleCondition`, required)
  - `status` (string, default `enabled`, enum: enabled, disabled): Status of the exclusion rule.
Responses:
- 200: Exclusion rule created successfully
  - `reply` (object)
    - `exclusion_id` (integer): ID of the new exclusion rule.
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 403: Forbidden. The caller lacks the required permission or scope for this action.
  - `error` (string)
- 422: Unprocessable entity. A field in the request is invalid. For example, a required field is missing, a value has the wrong type, the request has an unknown field, or `rule_condition` is invalid.
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `ExclusionRuleCondition` (object): Condition that defines which issues the rule excludes. Build it like a filter in the Issue Exclusions UI. **Structure** - The top level is an object with one key: `AND` or `OR`. - A single condition is an object with exactly three keys: `{"SEARCH_FIELD": <field>, "SEARCH_TYPE": <operator>, "SEARCH_VALUE": <value>}`. - `AND` takes a list of conditions and values groups. All of them must match. - A values group matches one field against several values. Use `{"OR": [...]}` with `eq` or `contains`, or `{"AND": [...]}` with `neq` or `not_contains`. It needs at least 2 conditions that use the same field and operator, with different values. - `OR` takes a list of at least 2 `AND` groups. The rule matches when any `AND` group matches. - No other nesting is supported. **Supported fields** Set `SEARCH_FIELD` to the field name shown in the Cortex UI. Names are not case-sensitive. | Field | Type | | ----- | ---- | | External Id | Text | | Name | Text | | Description | Text | | Detection Rule ID | Text | | Category | Text | | Resolution Comment | Text | | Assignee Email | Text | | Insert Time | Timestamp | | Issue Domain | Enum | | Detection Method | Enum | | Status | Enum | | Resolution Reason | Enum | | Severity | Enum | You can also use normalized issue fields, except JSON fields. A normalized field works only if its type is listed in the next table. **Operators by field type** | Type | `SEARCH_TYPE` | `SEARCH_VALUE` | | ---- | ------------- | -------------- | | Text | `eq`, `neq`, `contains`, `not_contains` | A string | | Enum | `eq`, `neq` | A display value, see below | | Boolean | `eq`, `neq` | `true` or `false` | | Number | `eq`, `gt`, `gte`, `lt`, `lte` | A number | | Timestamp | `range` | `{"from": <epoch ms>, "to": <epoch ms>}`. `from` cannot be later than `to`. | For a field that offers a fixed list of values in the Cortex UI, set `SEARCH_VALUE` to the value as the UI shows it, for example `High` for Severity. Values are not case-sensitive. If the value is not valid, the `422` error lists the allowed values.
  - (object): Condition that defines which issues the rule excludes. Build it like a filter in the Issue Exclusions UI. **Structure** - The top level is an object with one key: `AND` or `OR`. - A single condition is an object with exactly three keys: `{"SEARCH_FIELD": <field>, "SEARCH_TYPE": <operator>, "SEARCH_VALUE": <value>}`. - `AND` takes a list of conditions and values groups. All of them must match. - A values group matches one field against several values. Use `{"OR": [...]}` with `eq` or `contains`, or `{"AND": [...]}` with `neq` or `not_contains`. It needs at least 2 conditions that use the same field and operator, with different values. - `OR` takes a list of at least 2 `AND` groups. The rule matches when any `AND` group matches. - No other nesting is supported. **Supported fields** Set `SEARCH_FIELD` to the field name shown in the Cortex UI. Names are not case-sensitive. | Field | Type | | ----- | ---- | | External Id | Text | | Name | Text | | Description | Text | | Detection Rule ID | Text | | Category | Text | | Resolution Comment | Text | | Assignee Email | Text | | Insert Time | Timestamp | | Issue Domain | Enum | | Detection Method | Enum | | Status | Enum | | Resolution Reason | Enum | | Severity | Enum | You can also use normalized issue fields, except JSON fields. A normalized field works only if its type is listed in the next table. **Operators by field type** | Type | `SEARCH_TYPE` | `SEARCH_VALUE` | | ---- | ------------- | -------------- | | Text | `eq`, `neq`, `contains`, `not_contains` | A string | | Enum | `eq`, `neq` | A display value, see below | | Boolean | `eq`, `neq` | `true` or `false` | | Number | `eq`, `gt`, `gte`, `lt`, `lte` | A number | | Timestamp | `range` | `{"from": <epoch ms>, "to": <epoch ms>}`. `from` cannot be later than `to`. | For a field that offers a fixed list of values in the Cortex UI, set `SEARCH_VALUE` to the value as the UI shows it, for example `High` for Severity. Values are not case-sensitive. If the value is not valid, the `422` error lists the allowed values.

## Edit an issue exclusion rule

> This endpoint updates an existing issue exclusion rule. Provide the ID of the rule in \`exclusion\_id\` and the fields to change in \`update\_data\`. At least one field is required. \`apply\_on\_existing\_issues\` is required when you send \`rule\_condition\`.\
> \
> The API returns a \`400\` error when \`apply\_on\_existing\_issues\` is \`true\` and more than 100,000 existing issues match the condition. The API returns a \`403\` error when your scope does not cover the rule, a \`404\` error when the rule is not found, and a \`422\` error when a field in the request is invalid, for example a missing required field, a value of the wrong type, an unknown field, or an invalid \`rule\_condition\`.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue/exclusion_rules/edit/` (editIssueExclusionRule)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): ID of the exclusion rule and the fields to update.:
- `request_data` (object, required)
  - `exclusion_id` (integer, required, minimum 1): ID of the exclusion rule to edit
  - `update_data` (object, required): Fields to update. All properties are optional, but at least one is required.
    - `apply_on_existing_issues` (boolean): Whether to apply the rule to existing issues. `true` starts a new scan that excludes existing issues that match the rule, using the new `rule_condition` if you send one or the current condition if you do not. `false` sets `backward_scan_status` to `DISABLED`. It does not stop a scan that has already started, and it does not restore issues that an earlier scan excluded. Excluded issues can be restored only in the Cortex console. If you leave this field out, `backward_scan_status` does not change. Required when `rule_condition` is provided. When `true`, the request is rejected with a `400` error if more than 100,000 existing issues match.
    - `comment` (string): New comment on the exclusion rule.
    - `name` (string, minLength 1, maxLength 600): New name of the exclusion rule. Cannot be blank.
    - `rule_condition` (`ExclusionRuleCondition`)
    - `status` (string, enum: enabled, disabled): New status of the exclusion rule.
Responses:
- 200: Exclusion rule updated successfully
  - `reply` (object)
    - `exclusion_id` (integer): ID of the updated exclusion rule.
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 403: Forbidden. The caller lacks the required permission or scope for this action.
  - `error` (string)
- 404: Not found. The exclusion rule does not exist.
  - `error` (string)
- 422: Unprocessable entity. A field in the request is invalid. For example, a required field is missing, a value has the wrong type, the request has an unknown field, `update_data` is empty, or `rule_condition` is invalid.
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `ExclusionRuleCondition` (object): Condition that defines which issues the rule excludes. Build it like a filter in the Issue Exclusions UI. **Structure** - The top level is an object with one key: `AND` or `OR`. - A single condition is an object with exactly three keys: `{"SEARCH_FIELD": <field>, "SEARCH_TYPE": <operator>, "SEARCH_VALUE": <value>}`. - `AND` takes a list of conditions and values groups. All of them must match. - A values group matches one field against several values. Use `{"OR": [...]}` with `eq` or `contains`, or `{"AND": [...]}` with `neq` or `not_contains`. It needs at least 2 conditions that use the same field and operator, with different values. - `OR` takes a list of at least 2 `AND` groups. The rule matches when any `AND` group matches. - No other nesting is supported. **Supported fields** Set `SEARCH_FIELD` to the field name shown in the Cortex UI. Names are not case-sensitive. | Field | Type | | ----- | ---- | | External Id | Text | | Name | Text | | Description | Text | | Detection Rule ID | Text | | Category | Text | | Resolution Comment | Text | | Assignee Email | Text | | Insert Time | Timestamp | | Issue Domain | Enum | | Detection Method | Enum | | Status | Enum | | Resolution Reason | Enum | | Severity | Enum | You can also use normalized issue fields, except JSON fields. A normalized field works only if its type is listed in the next table. **Operators by field type** | Type | `SEARCH_TYPE` | `SEARCH_VALUE` | | ---- | ------------- | -------------- | | Text | `eq`, `neq`, `contains`, `not_contains` | A string | | Enum | `eq`, `neq` | A display value, see below | | Boolean | `eq`, `neq` | `true` or `false` | | Number | `eq`, `gt`, `gte`, `lt`, `lte` | A number | | Timestamp | `range` | `{"from": <epoch ms>, "to": <epoch ms>}`. `from` cannot be later than `to`. | For a field that offers a fixed list of values in the Cortex UI, set `SEARCH_VALUE` to the value as the UI shows it, for example `High` for Severity. Values are not case-sensitive. If the value is not valid, the `422` error lists the allowed values.
  - (object): Condition that defines which issues the rule excludes. Build it like a filter in the Issue Exclusions UI. **Structure** - The top level is an object with one key: `AND` or `OR`. - A single condition is an object with exactly three keys: `{"SEARCH_FIELD": <field>, "SEARCH_TYPE": <operator>, "SEARCH_VALUE": <value>}`. - `AND` takes a list of conditions and values groups. All of them must match. - A values group matches one field against several values. Use `{"OR": [...]}` with `eq` or `contains`, or `{"AND": [...]}` with `neq` or `not_contains`. It needs at least 2 conditions that use the same field and operator, with different values. - `OR` takes a list of at least 2 `AND` groups. The rule matches when any `AND` group matches. - No other nesting is supported. **Supported fields** Set `SEARCH_FIELD` to the field name shown in the Cortex UI. Names are not case-sensitive. | Field | Type | | ----- | ---- | | External Id | Text | | Name | Text | | Description | Text | | Detection Rule ID | Text | | Category | Text | | Resolution Comment | Text | | Assignee Email | Text | | Insert Time | Timestamp | | Issue Domain | Enum | | Detection Method | Enum | | Status | Enum | | Resolution Reason | Enum | | Severity | Enum | You can also use normalized issue fields, except JSON fields. A normalized field works only if its type is listed in the next table. **Operators by field type** | Type | `SEARCH_TYPE` | `SEARCH_VALUE` | | ---- | ------------- | -------------- | | Text | `eq`, `neq`, `contains`, `not_contains` | A string | | Enum | `eq`, `neq` | A display value, see below | | Boolean | `eq`, `neq` | `true` or `false` | | Number | `eq`, `gt`, `gte`, `lt`, `lte` | A number | | Timestamp | `range` | `{"from": <epoch ms>, "to": <epoch ms>}`. `from` cannot be later than `to`. | For a field that offers a fixed list of values in the Cortex UI, set `SEARCH_VALUE` to the value as the UI shows it, for example `High` for Severity. Values are not case-sensitive. If the value is not valid, the `422` error lists the allowed values.

## Delete an issue exclusion rule

> This endpoint deletes an issue exclusion rule.\
> \
> The API returns a \`403\` error when your scope does not cover the rule and a \`404\` error when the rule is not found.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Issues`

**POST** `/public_api/v1/issue/exclusion_rules/delete/` (deleteIssueExclusionRule)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): ID of the exclusion rule to delete.:
- `request_data` (object, required)
  - `exclusion_id` (integer, required, minimum 1): ID of the exclusion rule to delete
Responses:
- 200: Exclusion rule deleted successfully
  - `reply` (object)
    - `deleted_exclusion_id` (integer): ID of the deleted exclusion rule.
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 403: Forbidden. The caller lacks the required permission or scope for this action.
  - `error` (string)
- 404: Not found. The exclusion rule does not exist.
  - `error` (string)
- 422: Unprocessable entity. The request data is invalid.
  - `error` (string)
- 500: Internal server error
  - `error` (string)
