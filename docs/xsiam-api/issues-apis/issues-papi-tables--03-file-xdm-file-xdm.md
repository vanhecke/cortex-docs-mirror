# Additional References

Path: Cortex XSIAM APIs > Issues APIs > Additional References
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/issues-apis/issues-papi-tables
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/issues-apis/issues-papi-tables
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Part: 3 of 3

### File (XDM) [](#file-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| File Filename | `xdm.file.filename` | `TEXT` |
| File Group Id | `xdm.file.group_id` | `FLOAT` |
| File Group Name | `xdm.file.group_name` | `TEXT` |
| File Last Modified | `xdm.file.last_modified` | `TIMESTAMP` |
| File Metadata Change Time | `xdm.file.metadata_change_time` | `TIMESTAMP` |
| File Owner Id | `xdm.file.owner_id` | `FLOAT` |
| File Owner Name | `xdm.file.owner_name` | `TEXT` |
| File Path | `xdm.file.path` | `TEXT` |
| File Permissions Group | `xdm.file.permissions.group` | `TEXT` |
| File Permissions Others | `xdm.file.permissions.others` | `TEXT` |
| File Permissions Owner | `xdm.file.permissions.owner` | `TEXT` |
| File Position End Character | `xdm.file.position.end.character` | `FLOAT` |
| File Position End Line | `xdm.file.position.end.line` | `FLOAT` |
| File Position Start Character | `xdm.file.position.start.character` | `FLOAT` |
| File Position Start Line | `xdm.file.position.start.line` | `FLOAT` |
| File Sha256 | `xdm.file.sha256` | `TEXT` |
| File Size | `xdm.file.size` | `FLOAT` |
| File Volume Path | `xdm.file.volume_path` | `TEXT` |

### Cloud (XDM) [](#cloud-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Cloud Function Id | `xdm.cloud.function.id` | `TEXT` |
| Cloud Function Name | `xdm.cloud.function.name` | `TEXT` |
| Cloud Function Request Id | `xdm.cloud.function.request_id` | `TEXT` |
| Cloud Function Runtime | `xdm.cloud.function.runtime` | `TEXT` |
| Cloud Function Version | `xdm.cloud.function.version` | `TEXT` |
| Cloud Project | `xdm.cloud.project` | `TEXT` |
| Cloud Project Id | `xdm.cloud.project_id` | `TEXT` |
| Cloud Provider | `xdm.cloud.provider` | `ENUM` |
| Cloud Region | `xdm.cloud.region` | `TEXT` |

### Code (XDM) [](#code-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Code Git Branch | `xdm.code.git.branch` | `TEXT` |
| Code Git Commit Author Email | `xdm.code.git.commit.author.email` | `TEXT` |
| Code Git Commit Author Name | `xdm.code.git.commit.author.name` | `TEXT` |
| Code Git Commit Author Pretty Name | `xdm.code.git.commit.author.pretty_name` | `TEXT` |
| Code Git Commit Hash | `xdm.code.git.commit.hash` | `TEXT` |
| Code Git Commit Time | `xdm.code.git.commit.time` | `TIMESTAMP` |
| Code Git Contributors | `xdm.code.git.contributors` | `TEXT` |
| Code Git Provider | `xdm.code.git.provider` | `TEXT` |
| Code Iac Framework | `xdm.code.iac.framework` | `ENUM` |
| Code Scan Source | `xdm.code.scan_source` | `ENUM` |

### HTTP (XDM) [](#http-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Http Method | `xdm.http.method` | `ENUM` |
| Http Path | `xdm.http.path` | `TEXT` |
| Http Request Client Type | `xdm.http.request.client_type` | `TEXT` |
| Http Request Content Types | `xdm.http.request.content_types` | `TEXT` |
| Http Request User Agents | `xdm.http.request.user_agents` | `TEXT` |
| Http Response Content Types | `xdm.http.response.content_types` | `TEXT` |
| Http Response Status Code | `xdm.http.response.status_code` | `ENUM` |
| Http Version | `xdm.http.version` | `FLOAT` |

### Vulnerability (XDM) [](#vulnerability-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Vulnerability Cve Id | `xdm.vulnerability.cve_id` | `TEXT` |
| Vulnerability Cve Risk Factors | `xdm.vulnerability.cve_risk_factors` | `TEXT` |
| Vulnerability Cvss Score | `xdm.vulnerability.cvss_score` | `FLOAT` |
| Vulnerability Cvss Vector | `xdm.vulnerability.cvss_vector` | `TEXT` |
| Vulnerability Fix Versions | `xdm.vulnerability.fix_versions` | `TEXT` |
| Vulnerability Severity | `xdm.vulnerability.severity` | `ENUM` |

### Active Directory (XDM) [](#active-directory-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Active Directory Container Canonical Name | `xdm.active_directory.container.canonical_name` | `TEXT` |
| Active Directory Container Creation Time | `xdm.active_directory.container.creation_time` | `TIMESTAMP` |
| Active Directory Container Dn | `xdm.active_directory.container.dn` | `TEXT` |
| Active Directory Container Last Changed | `xdm.active_directory.container.last_changed` | `TIMESTAMP` |
| Active Directory Container Object Guid | `xdm.active_directory.container.object_guid` | `TEXT` |
| Active Directory Trust Attributes | `xdm.active_directory.trust.attributes` | `FLOAT` |
| Active Directory Trust Creation Time | `xdm.active_directory.trust.creation_time` | `TIMESTAMP` |
| Active Directory Trust Direction | `xdm.active_directory.trust.direction` | `ENUM` |
| Active Directory Trust Disallow Transivity | `xdm.active_directory.trust.disallow_transivity` | `BOOLEAN` |
| Active Directory Trust Dn | `xdm.active_directory.trust.dn` | `TEXT` |
| Active Directory Trust Forest Transitive | `xdm.active_directory.trust.forest_transitive` | `BOOLEAN` |
| Active Directory Trust Intra Forest | `xdm.active_directory.trust.intra_forest` | `BOOLEAN` |
| Active Directory Trust Is Sid Filtering Forest Aware | `xdm.active_directory.trust.is_sid_filtering_forest_aware` | `BOOLEAN` |
| Active Directory Trust Is Sid Filtering Quarantined | `xdm.active_directory.trust.is_sid_filtering_quarantined` | `BOOLEAN` |
| Active Directory Trust Last Changed | `xdm.active_directory.trust.last_changed` | `TIMESTAMP` |
| Active Directory Trust Selective Authentication | `xdm.active_directory.trust.selective_authentication` | `BOOLEAN` |
| Active Directory Trust Source Domain | `xdm.active_directory.trust.source_domain` | `TEXT` |
| Active Directory Trust Target Domain | `xdm.active_directory.trust.target_domain` | `TEXT` |
| Active Directory Trust Tgt Delegation | `xdm.active_directory.trust.tgt_delegation` | `BOOLEAN` |
| Active Directory Trust Type | `xdm.active_directory.trust.type` | `TEXT` |

### Kubernetes (XDM) [](#kubernetes-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Kubernetes Cluster Name | `xdm.kubernetes.cluster.name` | `TEXT` |
| Kubernetes Namespace Name | `xdm.kubernetes.namespace.name` | `TEXT` |

### Observer (XDM) [](#observer-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Observer Name | `xdm.observer.name` | `TEXT` |
| Observer Sub Type | `xdm.observer.sub_type` | `TEXT` |
| Observer Type | `xdm.observer.type` | `TEXT` |
| Observer Unique Identifier | `xdm.observer.unique_identifier` | `TEXT` |

### Secret (XDM) [](#secret-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Secret Layer Id | `xdm.secret.layer_id` | `TEXT` |
| Secret Secret Type | `xdm.secret.secret_type` | `ENUM` |
| Secret Snippet | `xdm.secret.snippet` | `TEXT` |
| Secret Unique Identifier | `xdm.secret.unique_identifier` | `TEXT` |
| Secret Validation | `xdm.secret.validation` | `ENUM` |

### Disk (XDM) [](#disk-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Disk Is Root | `xdm.disk.is_root` | `BOOLEAN` |
| Disk Name | `xdm.disk.name` | `TEXT` |
| Disk Partition Id | `xdm.disk.partition.id` | `TEXT` |
| Disk Partition Id Type | `xdm.disk.partition.id_type` | `ENUM` |

### DNS (XDM) [](#dns-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Dns Dns Question Name | `xdm.dns.dns_question.name` | `TEXT` |

### TLS (XDM) [](#tls-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Tls Cipher | `xdm.tls.cipher` | `TEXT` |
| Tls Protocol Version | `xdm.tls.protocol_version` | `TEXT` |

### Malware (XDM) [](#malware-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Malware Layer Id | `xdm.malware.layer_id` | `TEXT` |
| Malware Verdict | `xdm.malware.verdict` | `ENUM` |
| Malware Virus Total Link | `xdm.malware.virus_total_link` | `TEXT` |

### Software package (XDM) [](#software-package-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Software Package Dependency Type | `xdm.software_package.dependency_type` | `ENUM` |
| Software Package Installation Type | `xdm.software_package.installation_type` | `ENUM` |
| Software Package Language | `xdm.software_package.language` | `ENUM` |
| Software Package Layer Id | `xdm.software_package.layer_id` | `TEXT` |
| Software Package Package Manager | `xdm.software_package.package_manager` | `ENUM` |
| Software Package Purl | `xdm.software_package.purl` | `TEXT` |
| Software Package Type | `xdm.software_package.type` | `ENUM` |
| Software Package Version | `xdm.software_package.version` | `TEXT` |

### Application (XDM) [](#application-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Application Bundle Id | `xdm.application.bundle_id` | `TEXT` |

### Application protocol (XDM) [](#application-protocol-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Application Protocol | `xdm.application_protocol` | `TEXT` |

### Repository (XDM) [](#repository-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Repository Name | `xdm.repository.name` | `TEXT` |
| Repository Organization | `xdm.repository.organization` | `TEXT` |

### Organizational unit (XDM) [](#organizational-unit-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Organizational Unit Creation Time | `xdm.organizational_unit.creation_time` | `TIMESTAMP` |
| Organizational Unit Dn | `xdm.organizational_unit.dn` | `TEXT` |
| Organizational Unit Guid | `xdm.organizational_unit.guid` | `TEXT` |
| Organizational Unit Last Changed | `xdm.organizational_unit.last_changed` | `TIMESTAMP` |

### Security control (XDM) [](#security-control-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Security Control Effectiveness | `xdm.security_control.effectiveness` | `ENUM` |

### Event (XDM) [](#event-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Event Type | `xdm.event.type` | `TEXT` |

### Cloud security policy (XDM) [](#cloud-security-policy-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Cloudsec Policy Ids | `xdm.cloudsec_policy.ids` | `TEXT` |

### Application security (XDM) [](#application-security-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Appsec Deployed To Runtime | `xdm.appsec.deployed_to_runtime` | `BOOLEAN` |
| Appsec Impact | `xdm.appsec.impact` | `ENUM` |

### Data (XDM) [](#data-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Data Data Pattern | `xdm.data.data_pattern` | `TEXT` |
| Data Data Profile | `xdm.data.data_profile` | `TEXT` |
| Data Information Protection Label | `xdm.data.information_protection_label` | `JSON` |

### Domain (XDM) [](#domain-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Domain | `xdm.domain` | `TEXT` |
| Domain Clean Name | `xdm.domain.clean_name` | `TEXT` |
| Domain Clean Trimmed Name | `xdm.domain.clean_trimmed_name` | `TEXT` |
| Domain Dn | `xdm.domain.dn` | `TEXT` |
| Domain Domain Mode | `xdm.domain.domain_mode` | `ENUM` |
| Domain Forest | `xdm.domain.forest` | `TEXT` |
| Domain Infrastructure Master | `xdm.domain.infrastructure_master` | `TEXT` |
| Domain Name | `xdm.domain.name` | `TEXT` |
| Domain Pdc Emulator | `xdm.domain.pdc_emulator` | `TEXT` |
| Domain Rid Master | `xdm.domain.rid_master` | `TEXT` |
| Domain Security Properties Lockout Duration | `xdm.domain.security_properties.lockout_duration` | `FLOAT` |
| Domain Security Properties Lockout Threshold | `xdm.domain.security_properties.lockout_threshold` | `FLOAT` |
| Domain Security Properties Max Password Age | `xdm.domain.security_properties.max_password_age` | `FLOAT` |
| Domain Security Properties Min Password Length | `xdm.domain.security_properties.min_password_length` | `FLOAT` |
| Domain Security Properties Password Complexity Enabled | `xdm.domain.security_properties.password_complexity_enabled` | `BOOLEAN` |
| Domain Sid | `xdm.domain.sid` | `TEXT` |

### OWASP (XDM) [](#owasp-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Owasp Category | `xdm.owasp.category` | `TEXT` |

### Authentication methods (XDM) [](#authentication-methods-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Auth Methods | `xdm.auth_methods` | `TEXT` |

### Backlog status (XDM) [](#backlog-status-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Backlog Status | `xdm.backlog_status` | `ENUM` |

### Finding sources (XDM) [](#finding-sources-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Finding Sources | `xdm.finding_sources` | `ENUM` |

### Remediation owners (XDM) [](#remediation-owners-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Remediation Owners | `xdm.remediation_owners` | `TEXT` |

### URL (XDM) [](#url-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Url | `xdm.url` | `TEXT` |

### Resolution SLA (XDM) [](#resolution-sla-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Resolution SLA | `xdm.resolution_sla` | `JSON` |

### Resolution timer (XDM) [](#resolution-timer-xdm)

| Display name | Field name | Data type |
| --- | --- | --- |
| Resolution Timer | `xdm.resolution_timer` | `JSON` |
