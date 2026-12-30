xdm.event.id | String | The event ID within the original source. | docs/xdm-schema/fields/event.md
xdm.event.type | String | The event type. | docs/xdm-schema/fields/event.md
xdm.event.original_event_type | String | The original event type. | docs/xdm-schema/fields/event.md
xdm.event.operation | XDM_CONST.OPERATION_TYPE | The operation type. | docs/xdm-schema/fields/event.md
xdm.event.operation_sub_type | String | The operation sub-type. | docs/xdm-schema/fields/event.md
xdm.event.description | String | The event's message or description. | docs/xdm-schema/fields/event.md
xdm.event.tags | XDM_CONST.EVENT_TAG | List of tags that are related to the activity. | docs/xdm-schema/fields/event.md
xdm.event.outcome | XDM_CONST.OUTCOME | The result of this activity. | docs/xdm-schema/fields/event.md
xdm.event.outcome_reason | String | The reason for the outcome. | docs/xdm-schema/fields/event.md
xdm.event.duration | Number | The amount of time, in milliseconds, for the completion of the action. | docs/xdm-schema/fields/event.md
xdm.event.is_completed | Boolean | Whether the action was completed or is ongoing. | docs/xdm-schema/fields/event.md
xdm.event.log_level | XDM_CONST.LOG_LEVEL | The importance level of the event. | docs/xdm-schema/fields/event.md
xdm.event.format | String | The log format in which the data was sent. | docs/xdm-schema/fields/event.md
xdm.source.user_agent | String | The source user-agent. | docs/xdm-schema/fields/source.md
xdm.source.ipv4 | IPv4 | The source IPv4 address of the activity. | docs/xdm-schema/fields/source.md
xdm.source.ipv6 | IPv6 | The source IPv6 address of the activity. | docs/xdm-schema/fields/source.md
xdm.source.is_internal_ip | Boolean | Whether the source IP address is internal (auto-enriched field). | docs/xdm-schema/fields/source.md
xdm.source.port | Number | The source port. | docs/xdm-schema/fields/source.md
xdm.source.sent_bytes | Number | The amount of bytes transmitted by the source host. | docs/xdm-schema/fields/source.md
xdm.source.sent_packets | Number | The amount of packets transmitted by the source host. | docs/xdm-schema/fields/source.md
xdm.source.interface | String | The source interface address (usually the MAC address). | docs/xdm-schema/fields/source.md
xdm.source.zone | String | The region/zone of the source host. | docs/xdm-schema/fields/source.md
xdm.source.subnet | String | The subnet of the source IP address, in CIDR notation. | docs/xdm-schema/fields/source.md
xdm.source.vlan | Number | The VLAN of the source host. | docs/xdm-schema/fields/source.md
xdm.source.host.hostname | String | The host name of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.os_family | XDM_CONST.OS_FAMILY | The operating system of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.os | String | The specific operating system of the source host that initiated the activity, including version. | docs/xdm-schema/fields/source/host.md
xdm.source.host.os_distribution | XDM_CONST.OS_FAMILY | The operating system distribution of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.os_release | String | The operating system distro release of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.fqdn | String | The fully-qualified domain name (FQDN) of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.device_category | String | The device category of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.device_model | String | The device model of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.device_id | String | The unique device ID of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.ipv4_addresses | IPv4 | The IPv4 addresses of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.ipv6_addresses | IPv6 | The IPv6 addresses of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.ipv4_public_addresses | IPv4 | The IPv4 public addresses of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.ipv6_public_addresses | IPv6 | The IPv6 public addresses of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.mac_addresses | String | The MAC addresses of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.manufacturer | String | The device manufacturer of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.hardware_uuid | String | The unique hardware manufacturing ID of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.boot_time | Timestamp | The last known start up time of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.image | String | The image/runtime name/ID of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.memory | Number | The memory capacity size in bytes of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.state | XDM_CONST.HOST_STATE_TYPE | The state of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.host.found_in_vm_image | Boolean | Whether a finding present on of the source host that initiated the activity. | docs/xdm-schema/fields/source/host.md
xdm.source.agent.identifier | String | The ID of the agent on the host that initiated the activity. | docs/xdm-schema/fields/source/agent.md
xdm.source.agent.type | XDM_CONST.AGENT_TYPE | The type of the agent on the host that initiated the activity | docs/xdm-schema/fields/source/agent.md
xdm.source.agent.flavor | XDM_CONST.AGENT_FLAVOR | The agent operation type. | docs/xdm-schema/fields/source/agent.md
xdm.source.agent.version | String | The version of the agent on the host that initiated the activity. | docs/xdm-schema/fields/source/agent.md
xdm.source.agent.content_version | String | The content version of the agent on the host that initiated the activity. | docs/xdm-schema/fields/source/agent.md
xdm.source.agent.installation_time | Timestamp | The installation time of the agent on the host that initiated the activity. | docs/xdm-schema/fields/source/agent.md
xdm.source.agent.last_communicated_time | UnixMillis | The last time the agent on the host that initiated the activity communicated. | docs/xdm-schema/fields/source/agent.md
xdm.source.agent.installation_id | String | the installation ID of the agent on the host that initiated the activity. | docs/xdm-schema/fields/source/agent.md
xdm.source.agent.operational_status | XDM_CONST.AGENT_OPERATIONAL_STATUS | The operational status of the agent on the host that initiated the activity. | docs/xdm-schema/fields/source/agent.md
xdm.source.agent.operational_status_details | String | Additional details about the operational status of the agent on the host that initiated the activity. | docs/xdm-schema/fields/source/agent.md
xdm.source.identity.user_type | XDM_CONST.USER_TYPE | The type of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.identifier | String | The ID of the user, such as GUID, SID or any other ID that uniquely identifies the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.username | String | The user name used for identification of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.first_name | String | The first name of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.last_name | String | The last name of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.middle_name | String | The middle name of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.employee_id | String | The employee ID of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.badge_id | String | The work badge ID of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.ou | String | The organization unit of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.title | String | The work title of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.location | String | The work location of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.employee_type | String | The employee type of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.domain | String | The domain to which the identity who initiated the activity belongs. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.full_domain_name | String | The full domain name to which the identity who initiated the activity belongs. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.clean_domain_name | String | The clean domain name to which the identity who initiated the activity belongs. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.clean_trimmed_domain_name | String | The clean trimmed domain name to which the identity who initiated the activity belongs. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.is_password_changeable | Boolean | Whether the password of the identity who initiated the activity is changeable. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.is_password_expired | Boolean | Whether the password of the identity who initiated the activity has expired. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.is_password_required | Boolean | Whether the password of the identity who initiated the activity is required. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.is_disabled | Boolean | Whether the identity who initiated the activity is disabled. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.is_user_account_enabled | Boolean | Whether the identity who initiated the activity user account is enabled. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.groups | String | The groups to which the identity who initiated the activity belongs. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.roles | String | Current roles of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.identity_type | XDM_CONST.IDENTITY_TYPE | The identity type of the identity who initiated the activity (auto-enriched field). | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.netbios_domain | String | The subdomain of the identity who initiated the activity's DNS domain name. See https://docs.microsoft.com/en-us/exchange/disjoint-namespace-scenarios-exchange-2013-help#dns-and-netbios-domain-names (auto-enriched field). | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.sam_account_name | String | The logon name of the identity who initiated the activity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#samaccountname (auto-enriched field). | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.upn | String | The principal name of the identity who initiated the activity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#userprincipalname (auto-enriched field). | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.scope | XDM_CONST.SCOPE_TYPE | The scope of the identity who initiated the activity (auto-enriched field). | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.dn | String | The distinguished name of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.service_principal_names | String | An array of Service Principal Names (SPNs) associated with the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.os | String | The specific operating system of the identity who initiated the activity, including version. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.creation_time | UnixMillis | The creation time of the identity who initiated the activity | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.password_last_set | UnixMillis | The time when password of the identity who initiated the activity was last changed | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.is_password_never_expire | Boolean | Whether the password of the identity who initiated the activity never expires. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.has_admin_permissions | Boolean | Does the identity have administrative permissions. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.can_impersonate | Boolean | Indicates whether the Azure Entra ID user can impersonate app registrations (This attribute is based on the actions assigned to the user). | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.app_registrations_ids | String | List of Azure app registrations ids that the user owns. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.email | String | The email address of the identity (auto-enriched field). | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.last_login | UnixMillis | The time of last login | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.last_used | UnixMillis | The time of last login | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.has_mfa | Boolean | Does the user have MFA enabled | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.is_federated | Boolean | Whether the identity is federated. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.is_guest | Boolean | Whether the identity is guest. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.access_to_services | String | Which services this identity can access. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.number_of_roles | Number | Number of roles the identity can assume. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.number_of_policies | Number | Number of attached policies | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.number_of_bounded_identities | Number | How many identities can assume this role or bound to it. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.account_access | XDM_CONST.IDENTITY_ACCOUNT_ACCESS | The level of access that is granted to this identity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.managing_identities_count | Number | Number of identities who can manage this asset. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.last_managed_time | UnixMillis | The last time this asset was managed. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.sid | String | The Security Identifier (SID) of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.guid | String | The unique GUID of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.netbios | String | The Legacy short domain/workgroup name | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.netbios_sam_account_name | String | The Logon name in netbios sam account name form | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.access_levels | XDM_CONST.IDENTITY_ACCESS_LEVEL | The level of access that is granted to this identity | docs/xdm-schema/fields/source/identity.md
xdm.source.identity.idp.provider | XDM_CONST.IDENTITY_PROVIDER | The identity provider | docs/xdm-schema/fields/source/identity/idp.md
xdm.source.identity.app_registration.owners.id | String | The id of Azure Entra ID owner. | docs/xdm-schema/fields/source/identity/app-registration/owners.md
xdm.source.identity.app_registration.owners.userPrincipalName | String | The User Principal Name of Azure Entra ID owner. | docs/xdm-schema/fields/source/identity/app-registration/owners.md
xdm.source.identity.group.is_empty | Boolean | Is group empty. | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.is_nested | Boolean | Is nested | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.dn | String | The distinguished name of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.domain_name | String | The domain name of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.group_type | String | The type of the group (e.g., security). | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.guid | String | The unique GUID of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.sid | String | The Security Identifier (SID) of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.creation_time | UnixMillis | The creation time of the identity who initiated the activity | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.last_modified_time | UnixMillis | The last modification time to the group. | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.group.member_of | String | An array of the groups that this group is a member of. | docs/xdm-schema/fields/source/identity/group.md
xdm.source.identity.policy.is_empty | Boolean | Is policy empty. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.is_excessive | Boolean | Is excessive | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.guid | String | The unique GUID of the identity who initiated the activity. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.description | String | The description of the policy. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.owner | String | The owner of the policy. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.audit_account_logon_success | Boolean | Indicates whether successful account logon attempts are audited. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.audit_account_logon_failure | Boolean | Indicates whether failed account logon attempts are audited. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.is_lanman_hash_storage_disabled | Boolean | Indicates whether storage of LAN Manager hashes is disabled. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.is_ldap_signing_required | Boolean | Indicates whether LDAP signing is required. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.is_smb_server_signing_required | Boolean | Indicates whether SMB server signing is required. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.last_changed | UnixMillis | The timestamp of when the of the identity who initiated the activity was last changed. | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.creation_time | UnixMillis | The creation time of the identity who initiated the activity | docs/xdm-schema/fields/source/identity/policy.md
xdm.source.identity.policy.security_properties.min_password_length | Number | The minimum password length policy. | docs/xdm-schema/fields/source/identity/policy/security-properties.md
xdm.source.identity.policy.security_properties.max_password_age | Number | The maximum age of a password (in days). | docs/xdm-schema/fields/source/identity/policy/security-properties.md
xdm.source.identity.policy.security_properties.password_complexity_enabled | Boolean | Whether password complexity is enabled. | docs/xdm-schema/fields/source/identity/policy/security-properties.md
xdm.source.identity.policy.security_properties.lockout_threshold | Number | The number of failed sign-in attempts before an account is locked out. | docs/xdm-schema/fields/source/identity/policy/security-properties.md
xdm.source.identity.policy.security_properties.lockout_duration | Number | The duration for which an account is locked out. | docs/xdm-schema/fields/source/identity/policy/security-properties.md
xdm.source.identity.secret.is_unrotated | Boolean | Indicates whether the secret has never been rotated. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.is_expired | Boolean | The Secret has expired. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.last_rotation | UnixMillis | Timestamp (Unix millis) of the last successful rotation. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.next_rotation | UnixMillis | Timestamp (Unix millis) when the next rotation is scheduled. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.expiration_time | UnixMillis | Timestamp (Unix millis) when the expiration will occur. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.is_rotation_enabled | Boolean | Indicates whether automatic rotation is enabled for this secret. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.owning_service | String | The name of the service associated with the secret. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.version | String | The secret version. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.status | XDM_CONST.IDENTITY_SECRET_STATUS | The secret status. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.replicas_count | Number | Number of secret replicas. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.kms_key | String | Id of the KMS key uses to encrypt the secret value. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.vault | String | Id of the vault that stores the secret. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.service_account | String | The associated service account. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.last_used | UnixMillis | Timestamp (Unix millis) of last usage. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.secret.accessible_service_scope | XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE | Service accessible via this secret type. | docs/xdm-schema/fields/source/identity/secret.md
xdm.source.identity.access_keys.id | String | The ID of the access key | docs/xdm-schema/fields/source/identity/access-keys.md
xdm.source.identity.access_keys.is_enabled | Boolean | The status of the access key. | docs/xdm-schema/fields/source/identity/access-keys.md
xdm.source.identity.access_keys.expiration | Timestamp | The expiration date for the access key, if applicable. | docs/xdm-schema/fields/source/identity/access-keys.md
xdm.source.identity.access_keys.last_used | Timestamp | The last date that the access key was used. | docs/xdm-schema/fields/source/identity/access-keys.md
xdm.source.identity.access_statistics.services | Number | Total amount of services the identity has access to. | docs/xdm-schema/fields/source/identity/access-statistics.md
xdm.source.identity.access_statistics.resources | Number | Total amount of resources the identity has access to. | docs/xdm-schema/fields/source/identity/access-statistics.md
xdm.source.identity.access_statistics.sensitive_data | Number | Total amount of assets with sensitive data the identity has access to. | docs/xdm-schema/fields/source/identity/access-statistics.md
xdm.source.identity.key_management.created_by | String | The key management creator's name. | docs/xdm-schema/fields/source/identity/key-management.md
xdm.source.identity.key_management.last_modified | UnixMillis | Last modification time. | docs/xdm-schema/fields/source/identity/key-management.md
xdm.source.identity.key_management.last_modified_by | String | The last identity to modify this key management. | docs/xdm-schema/fields/source/identity/key-management.md
xdm.source.user.user_type | XDM_CONST.USER_TYPE | The type of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.identifier | String | The ID of the user, such as GUID, SID or any other ID that uniquely identifies the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.username | String | The user name used for identification of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.first_name | String | The first name of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.last_name | String | The last name of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.middle_name | String | The middle name of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.employee_id | String | The employee ID of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.badge_id | String | The work badge ID of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.ou | String | The organization unit of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.title | String | The work title of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.location | String | The work location of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.employee_type | String | The employee type of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.domain | String | The domain to which the user who initiated the activity belongs. | docs/xdm-schema/fields/source/user.md
xdm.source.user.full_domain_name | String | The full domain name to which the user who initiated the activity belongs. | docs/xdm-schema/fields/source/user.md
xdm.source.user.clean_domain_name | String | The clean domain name to which the user who initiated the activity belongs. | docs/xdm-schema/fields/source/user.md
xdm.source.user.clean_trimmed_domain_name | String | The clean trimmed domain name to which the user who initiated the activity belongs. | docs/xdm-schema/fields/source/user.md
xdm.source.user.is_password_changeable | Boolean | Whether the password of the user who initiated the activity is changeable. | docs/xdm-schema/fields/source/user.md
xdm.source.user.is_password_expired | Boolean | Whether the password of the user who initiated the activity has expired. | docs/xdm-schema/fields/source/user.md
xdm.source.user.is_password_required | Boolean | Whether the password of the user who initiated the activity is required. | docs/xdm-schema/fields/source/user.md
xdm.source.user.is_disabled | Boolean | Whether the user who initiated the activity is disabled. | docs/xdm-schema/fields/source/user.md
xdm.source.user.is_user_account_enabled | Boolean | Whether the user who initiated the activity user account is enabled. | docs/xdm-schema/fields/source/user.md
xdm.source.user.groups | String | The groups to which the user who initiated the activity belongs. | docs/xdm-schema/fields/source/user.md
xdm.source.user.roles | String | Current roles of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.identity_type | XDM_CONST.IDENTITY_TYPE | The identity type of the user who initiated the activity (auto-enriched field). | docs/xdm-schema/fields/source/user.md
xdm.source.user.netbios_domain | String | The subdomain of the user who initiated the activity's DNS domain name. See https://docs.microsoft.com/en-us/exchange/disjoint-namespace-scenarios-exchange-2013-help#dns-and-netbios-domain-names (auto-enriched field). | docs/xdm-schema/fields/source/user.md
xdm.source.user.sam_account_name | String | The logon name of the user who initiated the activity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#samaccountname (auto-enriched field). | docs/xdm-schema/fields/source/user.md
xdm.source.user.upn | String | The principal name of the user who initiated the activity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#userprincipalname (auto-enriched field). | docs/xdm-schema/fields/source/user.md
xdm.source.user.scope | XDM_CONST.SCOPE_TYPE | The scope of the user who initiated the activity (auto-enriched field). | docs/xdm-schema/fields/source/user.md
xdm.source.user.dn | String | The distinguished name of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.service_principal_names | String | An array of Service Principal Names (SPNs) associated with the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.os | String | The specific operating system of the user who initiated the activity, including version. | docs/xdm-schema/fields/source/user.md
xdm.source.user.creation_time | UnixMillis | The creation time of the user who initiated the activity | docs/xdm-schema/fields/source/user.md
xdm.source.user.password_last_set | UnixMillis | The time when password of the user who initiated the activity was last changed | docs/xdm-schema/fields/source/user.md
xdm.source.user.is_password_never_expire | Boolean | Whether the password of the user who initiated the activity never expires. | docs/xdm-schema/fields/source/user.md
xdm.source.user.has_admin_permissions | Boolean | Does the identity have administrative permissions. | docs/xdm-schema/fields/source/user.md
xdm.source.user.can_impersonate | Boolean | Indicates whether the Azure Entra ID user can impersonate app registrations (This attribute is based on the actions assigned to the user). | docs/xdm-schema/fields/source/user.md
xdm.source.user.app_registrations_ids | String | List of Azure app registrations ids that the user owns. | docs/xdm-schema/fields/source/user.md
xdm.source.user.email | String | The email address of the identity (auto-enriched field). | docs/xdm-schema/fields/source/user.md
xdm.source.user.last_login | UnixMillis | The time of last login | docs/xdm-schema/fields/source/user.md
xdm.source.user.last_used | UnixMillis | The time of last login | docs/xdm-schema/fields/source/user.md
xdm.source.user.has_mfa | Boolean | Does the user have MFA enabled | docs/xdm-schema/fields/source/user.md
xdm.source.user.is_federated | Boolean | Whether the identity is federated. | docs/xdm-schema/fields/source/user.md
xdm.source.user.is_guest | Boolean | Whether the identity is guest. | docs/xdm-schema/fields/source/user.md
xdm.source.user.access_to_services | String | Which services this identity can access. | docs/xdm-schema/fields/source/user.md
xdm.source.user.number_of_roles | Number | Number of roles the identity can assume. | docs/xdm-schema/fields/source/user.md
xdm.source.user.number_of_policies | Number | Number of attached policies | docs/xdm-schema/fields/source/user.md
xdm.source.user.number_of_bounded_identities | Number | How many identities can assume this role or bound to it. | docs/xdm-schema/fields/source/user.md
xdm.source.user.account_access | XDM_CONST.IDENTITY_ACCOUNT_ACCESS | The level of access that is granted to this identity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.managing_identities_count | Number | Number of identities who can manage this asset. | docs/xdm-schema/fields/source/user.md
xdm.source.user.last_managed_time | UnixMillis | The last time this asset was managed. | docs/xdm-schema/fields/source/user.md
xdm.source.user.sid | String | The Security Identifier (SID) of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.guid | String | The unique GUID of the user who initiated the activity. | docs/xdm-schema/fields/source/user.md
xdm.source.user.netbios | String | The Legacy short domain/workgroup name | docs/xdm-schema/fields/source/user.md
xdm.source.user.netbios_sam_account_name | String | The Logon name in netbios sam account name form | docs/xdm-schema/fields/source/user.md
xdm.source.user.access_levels | XDM_CONST.IDENTITY_ACCESS_LEVEL | The level of access that is granted to this identity | docs/xdm-schema/fields/source/user.md
xdm.source.user.idp.provider | XDM_CONST.IDENTITY_PROVIDER | The identity provider | docs/xdm-schema/fields/source/user/idp.md
xdm.source.user.app_registration.owners.id | String | The id of Azure Entra ID owner. | docs/xdm-schema/fields/source/user/app-registration/owners.md
xdm.source.user.app_registration.owners.userPrincipalName | String | The User Principal Name of Azure Entra ID owner. | docs/xdm-schema/fields/source/user/app-registration/owners.md
xdm.source.user.group.is_empty | Boolean | Is group empty. | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.is_nested | Boolean | Is nested | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.dn | String | The distinguished name of the user who initiated the activity. | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.domain_name | String | The domain name of the user who initiated the activity. | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.group_type | String | The type of the group (e.g., security). | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.guid | String | The unique GUID of the user who initiated the activity. | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.sid | String | The Security Identifier (SID) of the user who initiated the activity. | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.creation_time | UnixMillis | The creation time of the user who initiated the activity | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.last_modified_time | UnixMillis | The last modification time to the group. | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.group.member_of | String | An array of the groups that this group is a member of. | docs/xdm-schema/fields/source/user/group.md
xdm.source.user.policy.is_empty | Boolean | Is policy empty. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.is_excessive | Boolean | Is excessive | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.guid | String | The unique GUID of the user who initiated the activity. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.description | String | The description of the policy. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.owner | String | The owner of the policy. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.audit_account_logon_success | Boolean | Indicates whether successful account logon attempts are audited. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.audit_account_logon_failure | Boolean | Indicates whether failed account logon attempts are audited. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.is_lanman_hash_storage_disabled | Boolean | Indicates whether storage of LAN Manager hashes is disabled. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.is_ldap_signing_required | Boolean | Indicates whether LDAP signing is required. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.is_smb_server_signing_required | Boolean | Indicates whether SMB server signing is required. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.last_changed | UnixMillis | The timestamp of when the of the user who initiated the activity was last changed. | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.creation_time | UnixMillis | The creation time of the user who initiated the activity | docs/xdm-schema/fields/source/user/policy.md
xdm.source.user.policy.security_properties.min_password_length | Number | The minimum password length policy. | docs/xdm-schema/fields/source/user/policy/security-properties.md
xdm.source.user.policy.security_properties.max_password_age | Number | The maximum age of a password (in days). | docs/xdm-schema/fields/source/user/policy/security-properties.md
xdm.source.user.policy.security_properties.password_complexity_enabled | Boolean | Whether password complexity is enabled. | docs/xdm-schema/fields/source/user/policy/security-properties.md
xdm.source.user.policy.security_properties.lockout_threshold | Number | The number of failed sign-in attempts before an account is locked out. | docs/xdm-schema/fields/source/user/policy/security-properties.md
xdm.source.user.policy.security_properties.lockout_duration | Number | The duration for which an account is locked out. | docs/xdm-schema/fields/source/user/policy/security-properties.md
xdm.source.user.secret.is_unrotated | Boolean | Indicates whether the secret has never been rotated. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.is_expired | Boolean | The Secret has expired. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.last_rotation | UnixMillis | Timestamp (Unix millis) of the last successful rotation. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.next_rotation | UnixMillis | Timestamp (Unix millis) when the next rotation is scheduled. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.expiration_time | UnixMillis | Timestamp (Unix millis) when the expiration will occur. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.is_rotation_enabled | Boolean | Indicates whether automatic rotation is enabled for this secret. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.owning_service | String | The name of the service associated with the secret. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.version | String | The secret version. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.status | XDM_CONST.IDENTITY_SECRET_STATUS | The secret status. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.replicas_count | Number | Number of secret replicas. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.kms_key | String | Id of the KMS key uses to encrypt the secret value. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.vault | String | Id of the vault that stores the secret. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.service_account | String | The associated service account. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.last_used | UnixMillis | Timestamp (Unix millis) of last usage. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.secret.accessible_service_scope | XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE | Service accessible via this secret type. | docs/xdm-schema/fields/source/user/secret.md
xdm.source.user.access_keys.id | String | The ID of the access key | docs/xdm-schema/fields/source/user/access-keys.md
xdm.source.user.access_keys.is_enabled | Boolean | The status of the access key. | docs/xdm-schema/fields/source/user/access-keys.md
xdm.source.user.access_keys.expiration | Timestamp | The expiration date for the access key, if applicable. | docs/xdm-schema/fields/source/user/access-keys.md
xdm.source.user.access_keys.last_used | Timestamp | The last date that the access key was used. | docs/xdm-schema/fields/source/user/access-keys.md
xdm.source.user.access_statistics.services | Number | Total amount of services the identity has access to. | docs/xdm-schema/fields/source/user/access-statistics.md
xdm.source.user.access_statistics.resources | Number | Total amount of resources the identity has access to. | docs/xdm-schema/fields/source/user/access-statistics.md
xdm.source.user.access_statistics.sensitive_data | Number | Total amount of assets with sensitive data the identity has access to. | docs/xdm-schema/fields/source/user/access-statistics.md
xdm.source.user.key_management.created_by | String | The key management creator's name. | docs/xdm-schema/fields/source/user/key-management.md
xdm.source.user.key_management.last_modified | UnixMillis | Last modification time. | docs/xdm-schema/fields/source/user/key-management.md
xdm.source.user.key_management.last_modified_by | String | The last identity to modify this key management. | docs/xdm-schema/fields/source/user/key-management.md
xdm.source.location.country | String | The country of the source host (auto-enriched field). | docs/xdm-schema/fields/source/location.md
xdm.source.location.city | String | The city of the source host (auto-enriched field). | docs/xdm-schema/fields/source/location.md
xdm.source.location.continent | String | The continent of the source host (auto-enriched field). | docs/xdm-schema/fields/source/location.md
xdm.source.location.region | String | The region of the source host (auto-enriched field). | docs/xdm-schema/fields/source/location.md
xdm.source.location.latitude | Float | Latitude coordinate of the source host's location (auto-enriched field). | docs/xdm-schema/fields/source/location.md
xdm.source.location.longitude | Float | Longitude coordinate of the source host's location (auto-enriched field). | docs/xdm-schema/fields/source/location.md
xdm.source.location.timezone | String | Timezone in Continent/City format of the source host (auto-enriched field). | docs/xdm-schema/fields/source/location.md
xdm.source.process.name | String | The name of the source process. | docs/xdm-schema/fields/source/process.md
xdm.source.process.pid | Number | The ID of the source process, provided by the operating system. | docs/xdm-schema/fields/source/process.md
xdm.source.process.identifier | String | The unique ID of the source process, provided by the agent. | docs/xdm-schema/fields/source/process.md
xdm.source.process.command_line | String | The command line that the source process is executing. | docs/xdm-schema/fields/source/process.md
xdm.source.process.causality_id | String | The ID of the root process that triggered the chain that the source process is a part of. | docs/xdm-schema/fields/source/process.md
xdm.source.process.parent_id | String | The ID of the direct parent process that triggered the source process. | docs/xdm-schema/fields/source/process.md
xdm.source.process.integrity_level | Number | The mode of operation level in which the source process is running. | docs/xdm-schema/fields/source/process.md
xdm.source.process.thread_id | Number | The thread ID of the source process. | docs/xdm-schema/fields/source/process.md
xdm.source.process.is_injected | Boolean | Whether the source process's thread/activity is executed via process injection. | docs/xdm-schema/fields/source/process.md
xdm.source.process.container_id | String | ID of the container that is running the source process. | docs/xdm-schema/fields/source/process.md
xdm.source.process.executable.filename | String | The file name of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.path | String | The file path of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.directory | String | The file directory of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.extension | String | The file extension of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.file_type | String | The file type of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.md5 | MD5 | The MD5 hash signature for the source process executable content. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.sha256 | SHA256 | The SHA256 hash signature for the source process executable content. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.is_signed | Boolean | Whether the loaded module of the source process executable is signed. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.signer | String | The signer of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.signature_status | XDM_CONST.SIGNATURE_STATUS | The signature status of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.size | Number | Size in bytes of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.last_modified | UnixMillis | The last modified time (millisecs) of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.metadata_change_time | UnixMillis | The metadata last modification time (millisecs) of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.owner_id | Number | The owner id of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.owner_name | String | The owner name of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.group_id | Number | The group id of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.group_name | String | The group name of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.volume_path | String | The path identifies the file's precise location in the volume. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.contributors | Json | Git contributors and their last commit time of the source process executable. | docs/xdm-schema/fields/source/process/executable.md
xdm.source.process.executable.permissions.owner | String | The user permissions of the the file. | docs/xdm-schema/fields/source/process/executable/permissions.md
xdm.source.process.executable.permissions.group | String | The group permissions of the the file. | docs/xdm-schema/fields/source/process/executable/permissions.md
xdm.source.process.executable.permissions.others | String | The other permissions of the the file. | docs/xdm-schema/fields/source/process/executable/permissions.md
xdm.source.process.executable.position.start.line | Number | The start line number | docs/xdm-schema/fields/source/process/executable/position/start.md
xdm.source.process.executable.position.start.character | Number | The start character number in the line | docs/xdm-schema/fields/source/process/executable/position/start.md
xdm.source.process.executable.position.end.line | Number | The end line number | docs/xdm-schema/fields/source/process/executable/position/end.md
xdm.source.process.executable.position.end.character | Number | The end character number in the line | docs/xdm-schema/fields/source/process/executable/position/end.md
xdm.source.application.name | String | The name of the source application that initiated the activity. | docs/xdm-schema/fields/source/application.md
xdm.source.application.version | String | The version of the source application that initiated the activity. | docs/xdm-schema/fields/source/application.md
xdm.source.application.publisher | String | The publisher (vendor/company) of the source application that initiated the activity. | docs/xdm-schema/fields/source/application.md
xdm.source.application.installation_timestamp | String | The installation time of the source application that initiated the activity. | docs/xdm-schema/fields/source/application.md
xdm.source.application.from_appstore | Boolean | Whether the source application that initiated the activity was installed from an application store. | docs/xdm-schema/fields/source/application.md
xdm.source.application.bundle_id | String | The Bundle ID of the source application that initiated the activity. | docs/xdm-schema/fields/source/application.md
xdm.source.asn.as_number | Number | The autonomous system number (ASN) of the source IP address (auto-enriched field). | docs/xdm-schema/fields/source/asn.md
xdm.source.asn.as_name | String | The autonomous system name of the source IP address (auto-enriched field). | docs/xdm-schema/fields/source/asn.md
xdm.source.asn.isp | String | The autonomous system ISP name of the source IP address. | docs/xdm-schema/fields/source/asn.md
xdm.source.asn.domain | String | The autonomous system domain name of the source IP address | docs/xdm-schema/fields/source/asn.md
xdm.source.asn.is_proxy | Boolean | Indicates whether or not the the autonomous system of the source IP address is a proxy/VPN address (auto-enriched field). | docs/xdm-schema/fields/source/asn.md
xdm.source.cloud.provider | XDM_CONST.CLOUD_PROVIDER | The cloud provider. | docs/xdm-schema/fields/source/cloud.md
xdm.source.cloud.geo_region | String | The cloud provider's cloud geo region name. | docs/xdm-schema/fields/source/cloud.md
xdm.source.cloud.region | String | The cloud provider's cloud region name. | docs/xdm-schema/fields/source/cloud.md
xdm.source.cloud.zone | String | The cloud zone/sub region within a certain region in the cloud provider. | docs/xdm-schema/fields/source/cloud.md
xdm.source.cloud.project | String | The project name in which the log was reported. | docs/xdm-schema/fields/source/cloud.md
xdm.source.cloud.project_hierarchy | String | The project's parent folders / organization unit. | docs/xdm-schema/fields/source/cloud.md
xdm.source.cloud.project_id | String | The project id in which the log was reported. | docs/xdm-schema/fields/source/cloud.md
xdm.source.cloud.vpc_id | String | The VPC ID in which the cloud resource is located. | docs/xdm-schema/fields/source/cloud.md
xdm.source.cloud.service | XDM_CONST.CLOUD_SERVICE_TYPE | The cloud service name to which this cloud asset belongs to | docs/xdm-schema/fields/source/cloud.md
xdm.source.cloud.tags | Json | Extra identifying information related to the object | docs/xdm-schema/fields/source/cloud.md
xdm.source.cloud.function.id | String | A unique identifier of the function | docs/xdm-schema/fields/source/cloud/function.md
xdm.source.cloud.function.name | String | Function name | docs/xdm-schema/fields/source/cloud/function.md
xdm.source.cloud.function.version | String | Function version | docs/xdm-schema/fields/source/cloud/function.md
xdm.source.cloud.function.request_id | String | identifier of function invocation request | docs/xdm-schema/fields/source/cloud/function.md
xdm.source.cloud.function.runtime | String | function runtime provides a language-specific environment for the function to run | docs/xdm-schema/fields/source/cloud/function.md
xdm.source.cloud.function.arch | XDM_CONST.ARCH | The architecture {_of}. | docs/xdm-schema/fields/source/cloud/function.md
xdm.source.virtualization.script_name | String | The name of the script or automation component that executed the command referenced in the event. | docs/xdm-schema/fields/source/virtualization.md
xdm.source.virtualization.data_center.name | String | The name of the data center associated with the event. | docs/xdm-schema/fields/source/virtualization/data-center.md
xdm.source.virtualization.data_store.name | String | The name of the data store associated with the event. | docs/xdm-schema/fields/source/virtualization/data-store.md
xdm.source.virtualization.data_store.uuid | String | The unique identifier (UUID) of the data store associated with the event. | docs/xdm-schema/fields/source/virtualization/data-store.md
xdm.source.virtualization.task.name | String | The name of the task associated with the event. | docs/xdm-schema/fields/source/virtualization/task.md
xdm.source.virtualization.task.id | String | The unique identifier of the task associated with the event. | docs/xdm-schema/fields/source/virtualization/task.md
xdm.source.virtualization.vm.hostname | String | The host name of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.os_family | XDM_CONST.OS_FAMILY | The operating system of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.os | String | The specific operating system of the virtual machine, including version. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.os_distribution | XDM_CONST.OS_FAMILY | The operating system distribution of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.os_release | String | The operating system distro release of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.fqdn | String | The fully-qualified domain name (FQDN) of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.device_category | String | The device category of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.device_model | String | The device model of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.device_id | String | The unique device ID of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.ipv4_addresses | IPv4 | The IPv4 addresses of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.ipv6_addresses | IPv6 | The IPv6 addresses of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.ipv4_public_addresses | IPv4 | The IPv4 public addresses of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.ipv6_public_addresses | IPv6 | The IPv6 public addresses of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.mac_addresses | String | The MAC addresses of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.manufacturer | String | The device manufacturer of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.hardware_uuid | String | The unique hardware manufacturing ID of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.boot_time | Timestamp | The last known start up time of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.image | String | The image/runtime name/ID of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.memory | Number | The memory capacity size in bytes of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.state | XDM_CONST.HOST_STATE_TYPE | The state of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.source.virtualization.vm.found_in_vm_image | Boolean | Whether a finding present on of the virtual machine. | docs/xdm-schema/fields/source/virtualization/vm.md
xdm.intermediate.user_agent | String | The user-agent of the intermediate device. | docs/xdm-schema/fields/intermediate.md
xdm.intermediate.ipv4 | IPv4 | The intermediate IPv4 address of the activity. | docs/xdm-schema/fields/intermediate.md
xdm.intermediate.ipv6 | IPv6 | The intermediate IPv6 address of the activity. | docs/xdm-schema/fields/intermediate.md
xdm.intermediate.is_internal_ip | Boolean | Whether the intermediate IP address is internal (auto-enriched field). | docs/xdm-schema/fields/intermediate.md
xdm.intermediate.port | Number | The intermediate port. | docs/xdm-schema/fields/intermediate.md
xdm.intermediate.is_proxy | Boolean | Whether the intermediate device is a proxy. | docs/xdm-schema/fields/intermediate.md
xdm.intermediate.is_nat | Boolean | Whether the intermediate device is applying NAT. | docs/xdm-schema/fields/intermediate.md
xdm.intermediate.host.hostname | String | The host name of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.os_family | XDM_CONST.OS_FAMILY | The operating system of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.os | String | The specific operating system of the intermediate device that handled the activity, including version. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.os_distribution | XDM_CONST.OS_FAMILY | The operating system distribution of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.os_release | String | The operating system distro release of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.fqdn | String | The fully-qualified domain name (FQDN) of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.device_category | String | The device category of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.device_model | String | The device model of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.device_id | String | The unique device ID of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.ipv4_addresses | IPv4 | The IPv4 addresses of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.ipv6_addresses | IPv6 | The IPv6 addresses of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.ipv4_public_addresses | IPv4 | The IPv4 public addresses of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.ipv6_public_addresses | IPv6 | The IPv6 public addresses of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.mac_addresses | String | The MAC addresses of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.manufacturer | String | The device manufacturer of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.hardware_uuid | String | The unique hardware manufacturing ID of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.boot_time | Timestamp | The last known start up time of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.image | String | The image/runtime name/ID of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.memory | Number | The memory capacity size in bytes of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.state | XDM_CONST.HOST_STATE_TYPE | The state of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.host.found_in_vm_image | Boolean | Whether a finding present on of the intermediate device that handled the activity. | docs/xdm-schema/fields/intermediate/host.md
xdm.intermediate.location.country | String | The country of the intermediate device (auto-enriched field). | docs/xdm-schema/fields/intermediate/location.md
xdm.intermediate.location.city | String | The city of the intermediate device (auto-enriched field). | docs/xdm-schema/fields/intermediate/location.md
xdm.intermediate.location.continent | String | The continent of the intermediate device (auto-enriched field). | docs/xdm-schema/fields/intermediate/location.md
xdm.intermediate.location.region | String | The region of the intermediate device (auto-enriched field). | docs/xdm-schema/fields/intermediate/location.md
xdm.intermediate.location.latitude | Float | Latitude coordinate of the intermediate device's location (auto-enriched field). | docs/xdm-schema/fields/intermediate/location.md
xdm.intermediate.location.longitude | Float | Longitude coordinate of the intermediate device's location (auto-enriched field). | docs/xdm-schema/fields/intermediate/location.md
xdm.intermediate.location.timezone | String | Timezone in Continent/City format of the intermediate device (auto-enriched field). | docs/xdm-schema/fields/intermediate/location.md
xdm.intermediate.agent.identifier | String | The ID of the agent on the intermediate device. | docs/xdm-schema/fields/intermediate/agent.md
xdm.intermediate.agent.type | XDM_CONST.AGENT_TYPE | The type of the agent on the intermediate device | docs/xdm-schema/fields/intermediate/agent.md
xdm.intermediate.agent.flavor | XDM_CONST.AGENT_FLAVOR | The agent operation type. | docs/xdm-schema/fields/intermediate/agent.md
xdm.intermediate.agent.version | String | The version of the agent on the intermediate device. | docs/xdm-schema/fields/intermediate/agent.md
xdm.intermediate.agent.content_version | String | The content version of the agent on the intermediate device. | docs/xdm-schema/fields/intermediate/agent.md
xdm.intermediate.agent.installation_time | Timestamp | The installation time of the agent on the intermediate device. | docs/xdm-schema/fields/intermediate/agent.md
xdm.intermediate.agent.last_communicated_time | UnixMillis | The last time the agent on the intermediate device communicated. | docs/xdm-schema/fields/intermediate/agent.md
xdm.intermediate.agent.installation_id | String | the installation ID of the agent on the intermediate device. | docs/xdm-schema/fields/intermediate/agent.md
xdm.intermediate.agent.operational_status | XDM_CONST.AGENT_OPERATIONAL_STATUS | The operational status of the agent on the intermediate device. | docs/xdm-schema/fields/intermediate/agent.md
xdm.intermediate.agent.operational_status_details | String | Additional details about the operational status of the agent on the intermediate device. | docs/xdm-schema/fields/intermediate/agent.md
xdm.intermediate.identity.user_type | XDM_CONST.USER_TYPE | The type of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.identifier | String | The ID of the user, such as GUID, SID or any other ID that uniquely identifies the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.username | String | The user name used for identification of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.first_name | String | The first name of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.last_name | String | The last name of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.middle_name | String | The middle name of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.employee_id | String | The employee ID of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.badge_id | String | The work badge ID of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.ou | String | The organization unit of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.title | String | The work title of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.location | String | The work location of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.employee_type | String | The employee type of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.domain | String | The domain to which the intermediate identity belongs. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.full_domain_name | String | The full domain name to which the intermediate identity belongs. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.clean_domain_name | String | The clean domain name to which the intermediate identity belongs. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.clean_trimmed_domain_name | String | The clean trimmed domain name to which the intermediate identity belongs. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.is_password_changeable | Boolean | Whether the password of the intermediate identity is changeable. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.is_password_expired | Boolean | Whether the password of the intermediate identity has expired. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.is_password_required | Boolean | Whether the password of the intermediate identity is required. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.is_disabled | Boolean | Whether the intermediate identity is disabled. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.is_user_account_enabled | Boolean | Whether the intermediate identity user account is enabled. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.groups | String | The groups to which the intermediate identity belongs. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.roles | String | Current roles of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.identity_type | XDM_CONST.IDENTITY_TYPE | The identity type of the intermediate identity (auto-enriched field). | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.netbios_domain | String | The subdomain of the intermediate identity's DNS domain name. See https://docs.microsoft.com/en-us/exchange/disjoint-namespace-scenarios-exchange-2013-help#dns-and-netbios-domain-names (auto-enriched field). | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.sam_account_name | String | The logon name of the intermediate identity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#samaccountname (auto-enriched field). | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.upn | String | The principal name of the intermediate identity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#userprincipalname (auto-enriched field). | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.scope | XDM_CONST.SCOPE_TYPE | The scope of the intermediate identity (auto-enriched field). | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.dn | String | The distinguished name of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.service_principal_names | String | An array of Service Principal Names (SPNs) associated with the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.os | String | The specific operating system of the intermediate identity, including version. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.creation_time | UnixMillis | The creation time of the intermediate identity | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.password_last_set | UnixMillis | The time when password of the intermediate identity was last changed | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.is_password_never_expire | Boolean | Whether the password of the intermediate identity never expires. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.has_admin_permissions | Boolean | Does the identity have administrative permissions. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.can_impersonate | Boolean | Indicates whether the Azure Entra ID user can impersonate app registrations (This attribute is based on the actions assigned to the user). | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.app_registrations_ids | String | List of Azure app registrations ids that the user owns. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.email | String | The email address of the identity (auto-enriched field). | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.last_login | UnixMillis | The time of last login | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.last_used | UnixMillis | The time of last login | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.has_mfa | Boolean | Does the user have MFA enabled | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.is_federated | Boolean | Whether the identity is federated. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.is_guest | Boolean | Whether the identity is guest. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.access_to_services | String | Which services this identity can access. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.number_of_roles | Number | Number of roles the identity can assume. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.number_of_policies | Number | Number of attached policies | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.number_of_bounded_identities | Number | How many identities can assume this role or bound to it. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.account_access | XDM_CONST.IDENTITY_ACCOUNT_ACCESS | The level of access that is granted to this identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.managing_identities_count | Number | Number of identities who can manage this asset. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.last_managed_time | UnixMillis | The last time this asset was managed. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.sid | String | The Security Identifier (SID) of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.guid | String | The unique GUID of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.netbios | String | The Legacy short domain/workgroup name | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.netbios_sam_account_name | String | The Logon name in netbios sam account name form | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.access_levels | XDM_CONST.IDENTITY_ACCESS_LEVEL | The level of access that is granted to this identity | docs/xdm-schema/fields/intermediate/identity.md
xdm.intermediate.identity.idp.provider | XDM_CONST.IDENTITY_PROVIDER | The identity provider | docs/xdm-schema/fields/intermediate/identity/idp.md
xdm.intermediate.identity.app_registration.owners.id | String | The id of Azure Entra ID owner. | docs/xdm-schema/fields/intermediate/identity/app-registration/owners.md
xdm.intermediate.identity.app_registration.owners.userPrincipalName | String | The User Principal Name of Azure Entra ID owner. | docs/xdm-schema/fields/intermediate/identity/app-registration/owners.md
xdm.intermediate.identity.group.is_empty | Boolean | Is group empty. | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.is_nested | Boolean | Is nested | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.dn | String | The distinguished name of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.domain_name | String | The domain name of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.group_type | String | The type of the group (e.g., security). | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.guid | String | The unique GUID of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.sid | String | The Security Identifier (SID) of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.creation_time | UnixMillis | The creation time of the intermediate identity | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.last_modified_time | UnixMillis | The last modification time to the group. | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.group.member_of | String | An array of the groups that this group is a member of. | docs/xdm-schema/fields/intermediate/identity/group.md
xdm.intermediate.identity.policy.is_empty | Boolean | Is policy empty. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.is_excessive | Boolean | Is excessive | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.guid | String | The unique GUID of the intermediate identity. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.description | String | The description of the policy. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.owner | String | The owner of the policy. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.audit_account_logon_success | Boolean | Indicates whether successful account logon attempts are audited. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.audit_account_logon_failure | Boolean | Indicates whether failed account logon attempts are audited. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.is_lanman_hash_storage_disabled | Boolean | Indicates whether storage of LAN Manager hashes is disabled. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.is_ldap_signing_required | Boolean | Indicates whether LDAP signing is required. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.is_smb_server_signing_required | Boolean | Indicates whether SMB server signing is required. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.last_changed | UnixMillis | The timestamp of when the of the intermediate identity was last changed. | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.creation_time | UnixMillis | The creation time of the intermediate identity | docs/xdm-schema/fields/intermediate/identity/policy.md
xdm.intermediate.identity.policy.security_properties.min_password_length | Number | The minimum password length policy. | docs/xdm-schema/fields/intermediate/identity/policy/security-properties.md
xdm.intermediate.identity.policy.security_properties.max_password_age | Number | The maximum age of a password (in days). | docs/xdm-schema/fields/intermediate/identity/policy/security-properties.md
xdm.intermediate.identity.policy.security_properties.password_complexity_enabled | Boolean | Whether password complexity is enabled. | docs/xdm-schema/fields/intermediate/identity/policy/security-properties.md
xdm.intermediate.identity.policy.security_properties.lockout_threshold | Number | The number of failed sign-in attempts before an account is locked out. | docs/xdm-schema/fields/intermediate/identity/policy/security-properties.md
xdm.intermediate.identity.policy.security_properties.lockout_duration | Number | The duration for which an account is locked out. | docs/xdm-schema/fields/intermediate/identity/policy/security-properties.md
xdm.intermediate.identity.secret.is_unrotated | Boolean | Indicates whether the secret has never been rotated. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.is_expired | Boolean | The Secret has expired. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.last_rotation | UnixMillis | Timestamp (Unix millis) of the last successful rotation. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.next_rotation | UnixMillis | Timestamp (Unix millis) when the next rotation is scheduled. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.expiration_time | UnixMillis | Timestamp (Unix millis) when the expiration will occur. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.is_rotation_enabled | Boolean | Indicates whether automatic rotation is enabled for this secret. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.owning_service | String | The name of the service associated with the secret. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.version | String | The secret version. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.status | XDM_CONST.IDENTITY_SECRET_STATUS | The secret status. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.replicas_count | Number | Number of secret replicas. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.kms_key | String | Id of the KMS key uses to encrypt the secret value. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.vault | String | Id of the vault that stores the secret. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.service_account | String | The associated service account. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.last_used | UnixMillis | Timestamp (Unix millis) of last usage. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.secret.accessible_service_scope | XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE | Service accessible via this secret type. | docs/xdm-schema/fields/intermediate/identity/secret.md
xdm.intermediate.identity.access_keys.id | String | The ID of the access key | docs/xdm-schema/fields/intermediate/identity/access-keys.md
xdm.intermediate.identity.access_keys.is_enabled | Boolean | The status of the access key. | docs/xdm-schema/fields/intermediate/identity/access-keys.md
xdm.intermediate.identity.access_keys.expiration | Timestamp | The expiration date for the access key, if applicable. | docs/xdm-schema/fields/intermediate/identity/access-keys.md
xdm.intermediate.identity.access_keys.last_used | Timestamp | The last date that the access key was used. | docs/xdm-schema/fields/intermediate/identity/access-keys.md
xdm.intermediate.identity.access_statistics.services | Number | Total amount of services the identity has access to. | docs/xdm-schema/fields/intermediate/identity/access-statistics.md
xdm.intermediate.identity.access_statistics.resources | Number | Total amount of resources the identity has access to. | docs/xdm-schema/fields/intermediate/identity/access-statistics.md
xdm.intermediate.identity.access_statistics.sensitive_data | Number | Total amount of assets with sensitive data the identity has access to. | docs/xdm-schema/fields/intermediate/identity/access-statistics.md
xdm.intermediate.identity.key_management.created_by | String | The key management creator's name. | docs/xdm-schema/fields/intermediate/identity/key-management.md
xdm.intermediate.identity.key_management.last_modified | UnixMillis | Last modification time. | docs/xdm-schema/fields/intermediate/identity/key-management.md
xdm.intermediate.identity.key_management.last_modified_by | String | The last identity to modify this key management. | docs/xdm-schema/fields/intermediate/identity/key-management.md
xdm.intermediate.user.user_type | XDM_CONST.USER_TYPE | The type of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.identifier | String | The ID of the user, such as GUID, SID or any other ID that uniquely identifies the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.username | String | The user name used for identification of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.first_name | String | The first name of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.last_name | String | The last name of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.middle_name | String | The middle name of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.employee_id | String | The employee ID of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.badge_id | String | The work badge ID of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.ou | String | The organization unit of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.title | String | The work title of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.location | String | The work location of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.employee_type | String | The employee type of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.domain | String | The domain to which the intermediate user belongs. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.full_domain_name | String | The full domain name to which the intermediate user belongs. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.clean_domain_name | String | The clean domain name to which the intermediate user belongs. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.clean_trimmed_domain_name | String | The clean trimmed domain name to which the intermediate user belongs. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.is_password_changeable | Boolean | Whether the password of the intermediate user is changeable. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.is_password_expired | Boolean | Whether the password of the intermediate user has expired. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.is_password_required | Boolean | Whether the password of the intermediate user is required. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.is_disabled | Boolean | Whether the intermediate user is disabled. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.is_user_account_enabled | Boolean | Whether the intermediate user user account is enabled. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.groups | String | The groups to which the intermediate user belongs. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.roles | String | Current roles of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.identity_type | XDM_CONST.IDENTITY_TYPE | The identity type of the intermediate user (auto-enriched field). | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.netbios_domain | String | The subdomain of the intermediate user's DNS domain name. See https://docs.microsoft.com/en-us/exchange/disjoint-namespace-scenarios-exchange-2013-help#dns-and-netbios-domain-names (auto-enriched field). | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.sam_account_name | String | The logon name of the intermediate user. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#samaccountname (auto-enriched field). | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.upn | String | The principal name of the intermediate user. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#userprincipalname (auto-enriched field). | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.scope | XDM_CONST.SCOPE_TYPE | The scope of the intermediate user (auto-enriched field). | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.dn | String | The distinguished name of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.service_principal_names | String | An array of Service Principal Names (SPNs) associated with the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.os | String | The specific operating system of the intermediate user, including version. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.creation_time | UnixMillis | The creation time of the intermediate user | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.password_last_set | UnixMillis | The time when password of the intermediate user was last changed | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.is_password_never_expire | Boolean | Whether the password of the intermediate user never expires. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.has_admin_permissions | Boolean | Does the identity have administrative permissions. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.can_impersonate | Boolean | Indicates whether the Azure Entra ID user can impersonate app registrations (This attribute is based on the actions assigned to the user). | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.app_registrations_ids | String | List of Azure app registrations ids that the user owns. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.email | String | The email address of the identity (auto-enriched field). | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.last_login | UnixMillis | The time of last login | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.last_used | UnixMillis | The time of last login | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.has_mfa | Boolean | Does the user have MFA enabled | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.is_federated | Boolean | Whether the identity is federated. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.is_guest | Boolean | Whether the identity is guest. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.access_to_services | String | Which services this identity can access. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.number_of_roles | Number | Number of roles the identity can assume. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.number_of_policies | Number | Number of attached policies | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.number_of_bounded_identities | Number | How many identities can assume this role or bound to it. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.account_access | XDM_CONST.IDENTITY_ACCOUNT_ACCESS | The level of access that is granted to this identity. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.managing_identities_count | Number | Number of identities who can manage this asset. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.last_managed_time | UnixMillis | The last time this asset was managed. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.sid | String | The Security Identifier (SID) of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.guid | String | The unique GUID of the intermediate user. | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.netbios | String | The Legacy short domain/workgroup name | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.netbios_sam_account_name | String | The Logon name in netbios sam account name form | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.access_levels | XDM_CONST.IDENTITY_ACCESS_LEVEL | The level of access that is granted to this identity | docs/xdm-schema/fields/intermediate/user.md
xdm.intermediate.user.idp.provider | XDM_CONST.IDENTITY_PROVIDER | The identity provider | docs/xdm-schema/fields/intermediate/user/idp.md
xdm.intermediate.user.app_registration.owners.id | String | The id of Azure Entra ID owner. | docs/xdm-schema/fields/intermediate/user/app-registration/owners.md
xdm.intermediate.user.app_registration.owners.userPrincipalName | String | The User Principal Name of Azure Entra ID owner. | docs/xdm-schema/fields/intermediate/user/app-registration/owners.md
xdm.intermediate.user.group.is_empty | Boolean | Is group empty. | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.is_nested | Boolean | Is nested | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.dn | String | The distinguished name of the intermediate user. | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.domain_name | String | The domain name of the intermediate user. | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.group_type | String | The type of the group (e.g., security). | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.guid | String | The unique GUID of the intermediate user. | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.sid | String | The Security Identifier (SID) of the intermediate user. | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.creation_time | UnixMillis | The creation time of the intermediate user | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.last_modified_time | UnixMillis | The last modification time to the group. | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.group.member_of | String | An array of the groups that this group is a member of. | docs/xdm-schema/fields/intermediate/user/group.md
xdm.intermediate.user.policy.is_empty | Boolean | Is policy empty. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.is_excessive | Boolean | Is excessive | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.guid | String | The unique GUID of the intermediate user. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.description | String | The description of the policy. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.owner | String | The owner of the policy. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.audit_account_logon_success | Boolean | Indicates whether successful account logon attempts are audited. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.audit_account_logon_failure | Boolean | Indicates whether failed account logon attempts are audited. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.is_lanman_hash_storage_disabled | Boolean | Indicates whether storage of LAN Manager hashes is disabled. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.is_ldap_signing_required | Boolean | Indicates whether LDAP signing is required. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.is_smb_server_signing_required | Boolean | Indicates whether SMB server signing is required. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.last_changed | UnixMillis | The timestamp of when the of the intermediate user was last changed. | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.creation_time | UnixMillis | The creation time of the intermediate user | docs/xdm-schema/fields/intermediate/user/policy.md
xdm.intermediate.user.policy.security_properties.min_password_length | Number | The minimum password length policy. | docs/xdm-schema/fields/intermediate/user/policy/security-properties.md
xdm.intermediate.user.policy.security_properties.max_password_age | Number | The maximum age of a password (in days). | docs/xdm-schema/fields/intermediate/user/policy/security-properties.md
xdm.intermediate.user.policy.security_properties.password_complexity_enabled | Boolean | Whether password complexity is enabled. | docs/xdm-schema/fields/intermediate/user/policy/security-properties.md
xdm.intermediate.user.policy.security_properties.lockout_threshold | Number | The number of failed sign-in attempts before an account is locked out. | docs/xdm-schema/fields/intermediate/user/policy/security-properties.md
xdm.intermediate.user.policy.security_properties.lockout_duration | Number | The duration for which an account is locked out. | docs/xdm-schema/fields/intermediate/user/policy/security-properties.md
xdm.intermediate.user.secret.is_unrotated | Boolean | Indicates whether the secret has never been rotated. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.is_expired | Boolean | The Secret has expired. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.last_rotation | UnixMillis | Timestamp (Unix millis) of the last successful rotation. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.next_rotation | UnixMillis | Timestamp (Unix millis) when the next rotation is scheduled. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.expiration_time | UnixMillis | Timestamp (Unix millis) when the expiration will occur. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.is_rotation_enabled | Boolean | Indicates whether automatic rotation is enabled for this secret. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.owning_service | String | The name of the service associated with the secret. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.version | String | The secret version. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.status | XDM_CONST.IDENTITY_SECRET_STATUS | The secret status. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.replicas_count | Number | Number of secret replicas. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.kms_key | String | Id of the KMS key uses to encrypt the secret value. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.vault | String | Id of the vault that stores the secret. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.service_account | String | The associated service account. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.last_used | UnixMillis | Timestamp (Unix millis) of last usage. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.secret.accessible_service_scope | XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE | Service accessible via this secret type. | docs/xdm-schema/fields/intermediate/user/secret.md
xdm.intermediate.user.access_keys.id | String | The ID of the access key | docs/xdm-schema/fields/intermediate/user/access-keys.md
xdm.intermediate.user.access_keys.is_enabled | Boolean | The status of the access key. | docs/xdm-schema/fields/intermediate/user/access-keys.md
xdm.intermediate.user.access_keys.expiration | Timestamp | The expiration date for the access key, if applicable. | docs/xdm-schema/fields/intermediate/user/access-keys.md
xdm.intermediate.user.access_keys.last_used | Timestamp | The last date that the access key was used. | docs/xdm-schema/fields/intermediate/user/access-keys.md
xdm.intermediate.user.access_statistics.services | Number | Total amount of services the identity has access to. | docs/xdm-schema/fields/intermediate/user/access-statistics.md
xdm.intermediate.user.access_statistics.resources | Number | Total amount of resources the identity has access to. | docs/xdm-schema/fields/intermediate/user/access-statistics.md
xdm.intermediate.user.access_statistics.sensitive_data | Number | Total amount of assets with sensitive data the identity has access to. | docs/xdm-schema/fields/intermediate/user/access-statistics.md
xdm.intermediate.user.key_management.created_by | String | The key management creator's name. | docs/xdm-schema/fields/intermediate/user/key-management.md
xdm.intermediate.user.key_management.last_modified | UnixMillis | Last modification time. | docs/xdm-schema/fields/intermediate/user/key-management.md
xdm.intermediate.user.key_management.last_modified_by | String | The last identity to modify this key management. | docs/xdm-schema/fields/intermediate/user/key-management.md
xdm.intermediate.process.name | String | The name of the intermediate process. | docs/xdm-schema/fields/intermediate/process.md
xdm.intermediate.process.pid | Number | The ID of the intermediate process, provided by the operating system. | docs/xdm-schema/fields/intermediate/process.md
xdm.intermediate.process.identifier | String | The unique ID of the intermediate process, provided by the agent. | docs/xdm-schema/fields/intermediate/process.md
xdm.intermediate.process.command_line | String | The command line that the intermediate process is executing. | docs/xdm-schema/fields/intermediate/process.md
xdm.intermediate.process.causality_id | String | The ID of the root process that triggered the chain that the intermediate process is a part of. | docs/xdm-schema/fields/intermediate/process.md
xdm.intermediate.process.parent_id | String | The ID of the direct parent process that triggered the intermediate process. | docs/xdm-schema/fields/intermediate/process.md
xdm.intermediate.process.integrity_level | Number | The mode of operation level in which the intermediate process is running. | docs/xdm-schema/fields/intermediate/process.md
xdm.intermediate.process.thread_id | Number | The thread ID of the intermediate process. | docs/xdm-schema/fields/intermediate/process.md
xdm.intermediate.process.is_injected | Boolean | Whether the intermediate process's thread/activity is executed via process injection. | docs/xdm-schema/fields/intermediate/process.md
xdm.intermediate.process.container_id | String | ID of the container that is running the intermediate process. | docs/xdm-schema/fields/intermediate/process.md
xdm.intermediate.process.executable.filename | String | The file name of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.path | String | The file path of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.directory | String | The file directory of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.extension | String | The file extension of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.file_type | String | The file type of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.md5 | MD5 | The MD5 hash signature for the intermediate process executable content. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.sha256 | SHA256 | The SHA256 hash signature for the intermediate process executable content. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.is_signed | Boolean | Whether the loaded module of the intermediate process executable is signed. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.signer | String | The signer of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.signature_status | XDM_CONST.SIGNATURE_STATUS | The signature status of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.size | Number | Size in bytes of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.last_modified | UnixMillis | The last modified time (millisecs) of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.metadata_change_time | UnixMillis | The metadata last modification time (millisecs) of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.owner_id | Number | The owner id of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.owner_name | String | The owner name of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.group_id | Number | The group id of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.group_name | String | The group name of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.volume_path | String | The path identifies the file's precise location in the volume. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.contributors | Json | Git contributors and their last commit time of the intermediate process executable. | docs/xdm-schema/fields/intermediate/process/executable.md
xdm.intermediate.process.executable.permissions.owner | String | The user permissions of the the file. | docs/xdm-schema/fields/intermediate/process/executable/permissions.md
xdm.intermediate.process.executable.permissions.group | String | The group permissions of the the file. | docs/xdm-schema/fields/intermediate/process/executable/permissions.md
xdm.intermediate.process.executable.permissions.others | String | The other permissions of the the file. | docs/xdm-schema/fields/intermediate/process/executable/permissions.md
xdm.intermediate.process.executable.position.start.line | Number | The start line number | docs/xdm-schema/fields/intermediate/process/executable/position/start.md
xdm.intermediate.process.executable.position.start.character | Number | The start character number in the line | docs/xdm-schema/fields/intermediate/process/executable/position/start.md
xdm.intermediate.process.executable.position.end.line | Number | The end line number | docs/xdm-schema/fields/intermediate/process/executable/position/end.md
xdm.intermediate.process.executable.position.end.character | Number | The end character number in the line | docs/xdm-schema/fields/intermediate/process/executable/position/end.md
xdm.intermediate.application.name | String | The name of the intermediate application that handled the activity. | docs/xdm-schema/fields/intermediate/application.md
xdm.intermediate.application.version | String | The version of the intermediate application that handled the activity. | docs/xdm-schema/fields/intermediate/application.md
xdm.intermediate.application.publisher | String | The publisher (vendor/company) of the intermediate application that handled the activity. | docs/xdm-schema/fields/intermediate/application.md
xdm.intermediate.application.installation_timestamp | String | The installation time of the intermediate application that handled the activity. | docs/xdm-schema/fields/intermediate/application.md
xdm.intermediate.application.from_appstore | Boolean | Whether the intermediate application that handled the activity was installed from an application store. | docs/xdm-schema/fields/intermediate/application.md
xdm.intermediate.application.bundle_id | String | The Bundle ID of the intermediate application that handled the activity. | docs/xdm-schema/fields/intermediate/application.md
xdm.intermediate.asn.as_number | Number | The autonomous system number (ASN) of the intermediate IP address (auto-enriched field). | docs/xdm-schema/fields/intermediate/asn.md
xdm.intermediate.asn.as_name | String | The autonomous system name of the intermediate IP address (auto-enriched field). | docs/xdm-schema/fields/intermediate/asn.md
xdm.intermediate.asn.isp | String | The autonomous system ISP name of the intermediate IP address. | docs/xdm-schema/fields/intermediate/asn.md
xdm.intermediate.asn.domain | String | The autonomous system domain name of the intermediate IP address | docs/xdm-schema/fields/intermediate/asn.md
xdm.intermediate.asn.is_proxy | Boolean | Indicates whether or not the the autonomous system of the intermediate IP address is a proxy/VPN address (auto-enriched field). | docs/xdm-schema/fields/intermediate/asn.md
xdm.intermediate.cloud.provider | XDM_CONST.CLOUD_PROVIDER | The cloud provider. | docs/xdm-schema/fields/intermediate/cloud.md
xdm.intermediate.cloud.geo_region | String | The cloud provider's cloud geo region name. | docs/xdm-schema/fields/intermediate/cloud.md
xdm.intermediate.cloud.region | String | The cloud provider's cloud region name. | docs/xdm-schema/fields/intermediate/cloud.md
xdm.intermediate.cloud.zone | String | The cloud zone/sub region within a certain region in the cloud provider. | docs/xdm-schema/fields/intermediate/cloud.md
xdm.intermediate.cloud.project | String | The project name in which the log was reported. | docs/xdm-schema/fields/intermediate/cloud.md
xdm.intermediate.cloud.project_hierarchy | String | The project's parent folders / organization unit. | docs/xdm-schema/fields/intermediate/cloud.md
xdm.intermediate.cloud.project_id | String | The project id in which the log was reported. | docs/xdm-schema/fields/intermediate/cloud.md
xdm.intermediate.cloud.vpc_id | String | The VPC ID in which the cloud resource is located. | docs/xdm-schema/fields/intermediate/cloud.md
xdm.intermediate.cloud.service | XDM_CONST.CLOUD_SERVICE_TYPE | The cloud service name to which this cloud asset belongs to | docs/xdm-schema/fields/intermediate/cloud.md
xdm.intermediate.cloud.tags | Json | Extra identifying information related to the object | docs/xdm-schema/fields/intermediate/cloud.md
xdm.intermediate.cloud.function.id | String | A unique identifier of the function | docs/xdm-schema/fields/intermediate/cloud/function.md
xdm.intermediate.cloud.function.name | String | Function name | docs/xdm-schema/fields/intermediate/cloud/function.md
xdm.intermediate.cloud.function.version | String | Function version | docs/xdm-schema/fields/intermediate/cloud/function.md
xdm.intermediate.cloud.function.request_id | String | identifier of function invocation request | docs/xdm-schema/fields/intermediate/cloud/function.md
xdm.intermediate.cloud.function.runtime | String | function runtime provides a language-specific environment for the function to run | docs/xdm-schema/fields/intermediate/cloud/function.md
xdm.intermediate.cloud.function.arch | XDM_CONST.ARCH | The architecture {_of}. | docs/xdm-schema/fields/intermediate/cloud/function.md
xdm.target.ipv4 | IPv4 | The target IPv4 address of the activity. | docs/xdm-schema/fields/target.md
xdm.target.ipv6 | IPv6 | The target IPv6 address of the activity. | docs/xdm-schema/fields/target.md
xdm.target.is_internal_ip | Boolean | Whether the target IP address is internal (auto-enriched field). | docs/xdm-schema/fields/target.md
xdm.target.port | Number | The target port. | docs/xdm-schema/fields/target.md
xdm.target.sent_bytes | Number | The amount of bytes transmitted back by the target host. | docs/xdm-schema/fields/target.md
xdm.target.sent_packets | Number | The amount of packets transmitted back by the target host. | docs/xdm-schema/fields/target.md
xdm.target.interface | String | The target interface address (usually the MAC address). | docs/xdm-schema/fields/target.md
xdm.target.zone | String | The region/zone of the target host. | docs/xdm-schema/fields/target.md
xdm.target.subnet | String | The subnet of the target IP address, in CIDR notation. | docs/xdm-schema/fields/target.md
xdm.target.vlan | Number | The VLAN of the target host. | docs/xdm-schema/fields/target.md
xdm.target.domain | String | The domain that the client tried to access. | docs/xdm-schema/fields/target.md
xdm.target.url | String | The URL that the client tried to access. | docs/xdm-schema/fields/target.md
xdm.target.host.hostname | String | The host name of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.os_family | XDM_CONST.OS_FAMILY | The operating system of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.os | String | The specific operating system of the target host of the activity, including version. | docs/xdm-schema/fields/target/host.md
xdm.target.host.os_distribution | XDM_CONST.OS_FAMILY | The operating system distribution of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.os_release | String | The operating system distro release of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.fqdn | String | The fully-qualified domain name (FQDN) of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.device_category | String | The device category of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.device_model | String | The device model of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.device_id | String | The unique device ID of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.ipv4_addresses | IPv4 | The IPv4 addresses of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.ipv6_addresses | IPv6 | The IPv6 addresses of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.ipv4_public_addresses | IPv4 | The IPv4 public addresses of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.ipv6_public_addresses | IPv6 | The IPv6 public addresses of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.mac_addresses | String | The MAC addresses of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.manufacturer | String | The device manufacturer of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.hardware_uuid | String | The unique hardware manufacturing ID of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.boot_time | Timestamp | The last known start up time of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.image | String | The image/runtime name/ID of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.memory | Number | The memory capacity size in bytes of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.state | XDM_CONST.HOST_STATE_TYPE | The state of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.host.found_in_vm_image | Boolean | Whether a finding present on of the target host of the activity. | docs/xdm-schema/fields/target/host.md
xdm.target.agent.identifier | String | The ID of the agent on the target host. | docs/xdm-schema/fields/target/agent.md
xdm.target.agent.type | XDM_CONST.AGENT_TYPE | The type of the agent on the target host | docs/xdm-schema/fields/target/agent.md
xdm.target.agent.flavor | XDM_CONST.AGENT_FLAVOR | The agent operation type. | docs/xdm-schema/fields/target/agent.md
xdm.target.agent.version | String | The version of the agent on the target host. | docs/xdm-schema/fields/target/agent.md
xdm.target.agent.content_version | String | The content version of the agent on the target host. | docs/xdm-schema/fields/target/agent.md
xdm.target.agent.installation_time | Timestamp | The installation time of the agent on the target host. | docs/xdm-schema/fields/target/agent.md
xdm.target.agent.last_communicated_time | UnixMillis | The last time the agent on the target host communicated. | docs/xdm-schema/fields/target/agent.md
xdm.target.agent.installation_id | String | the installation ID of the agent on the target host. | docs/xdm-schema/fields/target/agent.md
xdm.target.agent.operational_status | XDM_CONST.AGENT_OPERATIONAL_STATUS | The operational status of the agent on the target host. | docs/xdm-schema/fields/target/agent.md
xdm.target.agent.operational_status_details | String | Additional details about the operational status of the agent on the target host. | docs/xdm-schema/fields/target/agent.md
xdm.target.identity.user_type | XDM_CONST.USER_TYPE | The type of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.identifier | String | The ID of the user, such as GUID, SID or any other ID that uniquely identifies the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.username | String | The user name used for identification of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.first_name | String | The first name of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.last_name | String | The last name of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.middle_name | String | The middle name of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.employee_id | String | The employee ID of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.badge_id | String | The work badge ID of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.ou | String | The organization unit of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.title | String | The work title of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.location | String | The work location of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.employee_type | String | The employee type of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.domain | String | The domain to which the target identity belongs. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.full_domain_name | String | The full domain name to which the target identity belongs. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.clean_domain_name | String | The clean domain name to which the target identity belongs. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.clean_trimmed_domain_name | String | The clean trimmed domain name to which the target identity belongs. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.is_password_changeable | Boolean | Whether the password of the target identity is changeable. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.is_password_expired | Boolean | Whether the password of the target identity has expired. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.is_password_required | Boolean | Whether the password of the target identity is required. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.is_disabled | Boolean | Whether the target identity is disabled. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.is_user_account_enabled | Boolean | Whether the target identity user account is enabled. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.groups | String | The groups to which the target identity belongs. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.roles | String | Current roles of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.identity_type | XDM_CONST.IDENTITY_TYPE | The identity type of the target identity (auto-enriched field). | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.netbios_domain | String | The subdomain of the target identity's DNS domain name. See https://docs.microsoft.com/en-us/exchange/disjoint-namespace-scenarios-exchange-2013-help#dns-and-netbios-domain-names (auto-enriched field). | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.sam_account_name | String | The logon name of the target identity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#samaccountname (auto-enriched field). | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.upn | String | The principal name of the target identity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#userprincipalname (auto-enriched field). | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.scope | XDM_CONST.SCOPE_TYPE | The scope of the target identity (auto-enriched field). | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.dn | String | The distinguished name of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.service_principal_names | String | An array of Service Principal Names (SPNs) associated with the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.os | String | The specific operating system of the target identity, including version. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.creation_time | UnixMillis | The creation time of the target identity | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.password_last_set | UnixMillis | The time when password of the target identity was last changed | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.is_password_never_expire | Boolean | Whether the password of the target identity never expires. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.has_admin_permissions | Boolean | Does the identity have administrative permissions. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.can_impersonate | Boolean | Indicates whether the Azure Entra ID user can impersonate app registrations (This attribute is based on the actions assigned to the user). | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.app_registrations_ids | String | List of Azure app registrations ids that the user owns. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.email | String | The email address of the identity (auto-enriched field). | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.last_login | UnixMillis | The time of last login | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.last_used | UnixMillis | The time of last login | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.has_mfa | Boolean | Does the user have MFA enabled | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.is_federated | Boolean | Whether the identity is federated. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.is_guest | Boolean | Whether the identity is guest. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.access_to_services | String | Which services this identity can access. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.number_of_roles | Number | Number of roles the identity can assume. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.number_of_policies | Number | Number of attached policies | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.number_of_bounded_identities | Number | How many identities can assume this role or bound to it. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.account_access | XDM_CONST.IDENTITY_ACCOUNT_ACCESS | The level of access that is granted to this identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.managing_identities_count | Number | Number of identities who can manage this asset. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.last_managed_time | UnixMillis | The last time this asset was managed. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.sid | String | The Security Identifier (SID) of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.guid | String | The unique GUID of the target identity. | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.netbios | String | The Legacy short domain/workgroup name | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.netbios_sam_account_name | String | The Logon name in netbios sam account name form | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.access_levels | XDM_CONST.IDENTITY_ACCESS_LEVEL | The level of access that is granted to this identity | docs/xdm-schema/fields/target/identity.md
xdm.target.identity.idp.provider | XDM_CONST.IDENTITY_PROVIDER | The identity provider | docs/xdm-schema/fields/target/identity/idp.md
xdm.target.identity.app_registration.owners.id | String | The id of Azure Entra ID owner. | docs/xdm-schema/fields/target/identity/app-registration/owners.md
xdm.target.identity.app_registration.owners.userPrincipalName | String | The User Principal Name of Azure Entra ID owner. | docs/xdm-schema/fields/target/identity/app-registration/owners.md
xdm.target.identity.group.is_empty | Boolean | Is group empty. | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.is_nested | Boolean | Is nested | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.dn | String | The distinguished name of the target identity. | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.domain_name | String | The domain name of the target identity. | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.group_type | String | The type of the group (e.g., security). | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.guid | String | The unique GUID of the target identity. | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.sid | String | The Security Identifier (SID) of the target identity. | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.creation_time | UnixMillis | The creation time of the target identity | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.last_modified_time | UnixMillis | The last modification time to the group. | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.group.member_of | String | An array of the groups that this group is a member of. | docs/xdm-schema/fields/target/identity/group.md
xdm.target.identity.policy.is_empty | Boolean | Is policy empty. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.is_excessive | Boolean | Is excessive | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.guid | String | The unique GUID of the target identity. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.description | String | The description of the policy. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.owner | String | The owner of the policy. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.audit_account_logon_success | Boolean | Indicates whether successful account logon attempts are audited. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.audit_account_logon_failure | Boolean | Indicates whether failed account logon attempts are audited. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.is_lanman_hash_storage_disabled | Boolean | Indicates whether storage of LAN Manager hashes is disabled. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.is_ldap_signing_required | Boolean | Indicates whether LDAP signing is required. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.is_smb_server_signing_required | Boolean | Indicates whether SMB server signing is required. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.last_changed | UnixMillis | The timestamp of when the of the target identity was last changed. | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.creation_time | UnixMillis | The creation time of the target identity | docs/xdm-schema/fields/target/identity/policy.md
xdm.target.identity.policy.security_properties.min_password_length | Number | The minimum password length policy. | docs/xdm-schema/fields/target/identity/policy/security-properties.md
xdm.target.identity.policy.security_properties.max_password_age | Number | The maximum age of a password (in days). | docs/xdm-schema/fields/target/identity/policy/security-properties.md
xdm.target.identity.policy.security_properties.password_complexity_enabled | Boolean | Whether password complexity is enabled. | docs/xdm-schema/fields/target/identity/policy/security-properties.md
xdm.target.identity.policy.security_properties.lockout_threshold | Number | The number of failed sign-in attempts before an account is locked out. | docs/xdm-schema/fields/target/identity/policy/security-properties.md
xdm.target.identity.policy.security_properties.lockout_duration | Number | The duration for which an account is locked out. | docs/xdm-schema/fields/target/identity/policy/security-properties.md
xdm.target.identity.secret.is_unrotated | Boolean | Indicates whether the secret has never been rotated. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.is_expired | Boolean | The Secret has expired. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.last_rotation | UnixMillis | Timestamp (Unix millis) of the last successful rotation. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.next_rotation | UnixMillis | Timestamp (Unix millis) when the next rotation is scheduled. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.expiration_time | UnixMillis | Timestamp (Unix millis) when the expiration will occur. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.is_rotation_enabled | Boolean | Indicates whether automatic rotation is enabled for this secret. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.owning_service | String | The name of the service associated with the secret. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.version | String | The secret version. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.status | XDM_CONST.IDENTITY_SECRET_STATUS | The secret status. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.replicas_count | Number | Number of secret replicas. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.kms_key | String | Id of the KMS key uses to encrypt the secret value. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.vault | String | Id of the vault that stores the secret. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.service_account | String | The associated service account. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.last_used | UnixMillis | Timestamp (Unix millis) of last usage. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.secret.accessible_service_scope | XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE | Service accessible via this secret type. | docs/xdm-schema/fields/target/identity/secret.md
xdm.target.identity.access_keys.id | String | The ID of the access key | docs/xdm-schema/fields/target/identity/access-keys.md
xdm.target.identity.access_keys.is_enabled | Boolean | The status of the access key. | docs/xdm-schema/fields/target/identity/access-keys.md
xdm.target.identity.access_keys.expiration | Timestamp | The expiration date for the access key, if applicable. | docs/xdm-schema/fields/target/identity/access-keys.md
xdm.target.identity.access_keys.last_used | Timestamp | The last date that the access key was used. | docs/xdm-schema/fields/target/identity/access-keys.md
xdm.target.identity.access_statistics.services | Number | Total amount of services the identity has access to. | docs/xdm-schema/fields/target/identity/access-statistics.md
xdm.target.identity.access_statistics.resources | Number | Total amount of resources the identity has access to. | docs/xdm-schema/fields/target/identity/access-statistics.md
xdm.target.identity.access_statistics.sensitive_data | Number | Total amount of assets with sensitive data the identity has access to. | docs/xdm-schema/fields/target/identity/access-statistics.md
xdm.target.identity.key_management.created_by | String | The key management creator's name. | docs/xdm-schema/fields/target/identity/key-management.md
xdm.target.identity.key_management.last_modified | UnixMillis | Last modification time. | docs/xdm-schema/fields/target/identity/key-management.md
xdm.target.identity.key_management.last_modified_by | String | The last identity to modify this key management. | docs/xdm-schema/fields/target/identity/key-management.md
xdm.target.user.user_type | XDM_CONST.USER_TYPE | The type of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.identifier | String | The ID of the user, such as GUID, SID or any other ID that uniquely identifies the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.username | String | The user name used for identification of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.first_name | String | The first name of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.last_name | String | The last name of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.middle_name | String | The middle name of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.employee_id | String | The employee ID of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.badge_id | String | The work badge ID of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.ou | String | The organization unit of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.title | String | The work title of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.location | String | The work location of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.employee_type | String | The employee type of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.domain | String | The domain to which the target user belongs. | docs/xdm-schema/fields/target/user.md
xdm.target.user.full_domain_name | String | The full domain name to which the target user belongs. | docs/xdm-schema/fields/target/user.md
xdm.target.user.clean_domain_name | String | The clean domain name to which the target user belongs. | docs/xdm-schema/fields/target/user.md
xdm.target.user.clean_trimmed_domain_name | String | The clean trimmed domain name to which the target user belongs. | docs/xdm-schema/fields/target/user.md
xdm.target.user.is_password_changeable | Boolean | Whether the password of the target user is changeable. | docs/xdm-schema/fields/target/user.md
xdm.target.user.is_password_expired | Boolean | Whether the password of the target user has expired. | docs/xdm-schema/fields/target/user.md
xdm.target.user.is_password_required | Boolean | Whether the password of the target user is required. | docs/xdm-schema/fields/target/user.md
xdm.target.user.is_disabled | Boolean | Whether the target user is disabled. | docs/xdm-schema/fields/target/user.md
xdm.target.user.is_user_account_enabled | Boolean | Whether the target user user account is enabled. | docs/xdm-schema/fields/target/user.md
xdm.target.user.groups | String | The groups to which the target user belongs. | docs/xdm-schema/fields/target/user.md
xdm.target.user.roles | String | Current roles of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.identity_type | XDM_CONST.IDENTITY_TYPE | The identity type of the target user (auto-enriched field). | docs/xdm-schema/fields/target/user.md
xdm.target.user.netbios_domain | String | The subdomain of the target user's DNS domain name. See https://docs.microsoft.com/en-us/exchange/disjoint-namespace-scenarios-exchange-2013-help#dns-and-netbios-domain-names (auto-enriched field). | docs/xdm-schema/fields/target/user.md
xdm.target.user.sam_account_name | String | The logon name of the target user. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#samaccountname (auto-enriched field). | docs/xdm-schema/fields/target/user.md
xdm.target.user.upn | String | The principal name of the target user. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#userprincipalname (auto-enriched field). | docs/xdm-schema/fields/target/user.md
xdm.target.user.scope | XDM_CONST.SCOPE_TYPE | The scope of the target user (auto-enriched field). | docs/xdm-schema/fields/target/user.md
xdm.target.user.dn | String | The distinguished name of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.service_principal_names | String | An array of Service Principal Names (SPNs) associated with the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.os | String | The specific operating system of the target user, including version. | docs/xdm-schema/fields/target/user.md
xdm.target.user.creation_time | UnixMillis | The creation time of the target user | docs/xdm-schema/fields/target/user.md
xdm.target.user.password_last_set | UnixMillis | The time when password of the target user was last changed | docs/xdm-schema/fields/target/user.md
xdm.target.user.is_password_never_expire | Boolean | Whether the password of the target user never expires. | docs/xdm-schema/fields/target/user.md
xdm.target.user.has_admin_permissions | Boolean | Does the identity have administrative permissions. | docs/xdm-schema/fields/target/user.md
xdm.target.user.can_impersonate | Boolean | Indicates whether the Azure Entra ID user can impersonate app registrations (This attribute is based on the actions assigned to the user). | docs/xdm-schema/fields/target/user.md
xdm.target.user.app_registrations_ids | String | List of Azure app registrations ids that the user owns. | docs/xdm-schema/fields/target/user.md
xdm.target.user.email | String | The email address of the identity (auto-enriched field). | docs/xdm-schema/fields/target/user.md
xdm.target.user.last_login | UnixMillis | The time of last login | docs/xdm-schema/fields/target/user.md
xdm.target.user.last_used | UnixMillis | The time of last login | docs/xdm-schema/fields/target/user.md
xdm.target.user.has_mfa | Boolean | Does the user have MFA enabled | docs/xdm-schema/fields/target/user.md
xdm.target.user.is_federated | Boolean | Whether the identity is federated. | docs/xdm-schema/fields/target/user.md
xdm.target.user.is_guest | Boolean | Whether the identity is guest. | docs/xdm-schema/fields/target/user.md
xdm.target.user.access_to_services | String | Which services this identity can access. | docs/xdm-schema/fields/target/user.md
xdm.target.user.number_of_roles | Number | Number of roles the identity can assume. | docs/xdm-schema/fields/target/user.md
xdm.target.user.number_of_policies | Number | Number of attached policies | docs/xdm-schema/fields/target/user.md
xdm.target.user.number_of_bounded_identities | Number | How many identities can assume this role or bound to it. | docs/xdm-schema/fields/target/user.md
xdm.target.user.account_access | XDM_CONST.IDENTITY_ACCOUNT_ACCESS | The level of access that is granted to this identity. | docs/xdm-schema/fields/target/user.md
xdm.target.user.managing_identities_count | Number | Number of identities who can manage this asset. | docs/xdm-schema/fields/target/user.md
xdm.target.user.last_managed_time | UnixMillis | The last time this asset was managed. | docs/xdm-schema/fields/target/user.md
xdm.target.user.sid | String | The Security Identifier (SID) of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.guid | String | The unique GUID of the target user. | docs/xdm-schema/fields/target/user.md
xdm.target.user.netbios | String | The Legacy short domain/workgroup name | docs/xdm-schema/fields/target/user.md
xdm.target.user.netbios_sam_account_name | String | The Logon name in netbios sam account name form | docs/xdm-schema/fields/target/user.md
xdm.target.user.access_levels | XDM_CONST.IDENTITY_ACCESS_LEVEL | The level of access that is granted to this identity | docs/xdm-schema/fields/target/user.md
xdm.target.user.idp.provider | XDM_CONST.IDENTITY_PROVIDER | The identity provider | docs/xdm-schema/fields/target/user/idp.md
xdm.target.user.app_registration.owners.id | String | The id of Azure Entra ID owner. | docs/xdm-schema/fields/target/user/app-registration/owners.md
xdm.target.user.app_registration.owners.userPrincipalName | String | The User Principal Name of Azure Entra ID owner. | docs/xdm-schema/fields/target/user/app-registration/owners.md
xdm.target.user.group.is_empty | Boolean | Is group empty. | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.is_nested | Boolean | Is nested | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.dn | String | The distinguished name of the target user. | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.domain_name | String | The domain name of the target user. | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.group_type | String | The type of the group (e.g., security). | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.guid | String | The unique GUID of the target user. | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.sid | String | The Security Identifier (SID) of the target user. | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.creation_time | UnixMillis | The creation time of the target user | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.last_modified_time | UnixMillis | The last modification time to the group. | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.group.member_of | String | An array of the groups that this group is a member of. | docs/xdm-schema/fields/target/user/group.md
xdm.target.user.policy.is_empty | Boolean | Is policy empty. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.number_of_users | Number | Amount of user members. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.number_of_groups | Number | Amount of group members. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.is_excessive | Boolean | Is excessive | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.guid | String | The unique GUID of the target user. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.description | String | The description of the policy. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.owner | String | The owner of the policy. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.audit_account_logon_success | Boolean | Indicates whether successful account logon attempts are audited. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.audit_account_logon_failure | Boolean | Indicates whether failed account logon attempts are audited. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.is_lanman_hash_storage_disabled | Boolean | Indicates whether storage of LAN Manager hashes is disabled. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.is_ldap_signing_required | Boolean | Indicates whether LDAP signing is required. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.is_smb_server_signing_required | Boolean | Indicates whether SMB server signing is required. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.last_changed | UnixMillis | The timestamp of when the of the target user was last changed. | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.creation_time | UnixMillis | The creation time of the target user | docs/xdm-schema/fields/target/user/policy.md
xdm.target.user.policy.security_properties.min_password_length | Number | The minimum password length policy. | docs/xdm-schema/fields/target/user/policy/security-properties.md
xdm.target.user.policy.security_properties.max_password_age | Number | The maximum age of a password (in days). | docs/xdm-schema/fields/target/user/policy/security-properties.md
xdm.target.user.policy.security_properties.password_complexity_enabled | Boolean | Whether password complexity is enabled. | docs/xdm-schema/fields/target/user/policy/security-properties.md
xdm.target.user.policy.security_properties.lockout_threshold | Number | The number of failed sign-in attempts before an account is locked out. | docs/xdm-schema/fields/target/user/policy/security-properties.md
xdm.target.user.policy.security_properties.lockout_duration | Number | The duration for which an account is locked out. | docs/xdm-schema/fields/target/user/policy/security-properties.md
xdm.target.user.secret.is_unrotated | Boolean | Indicates whether the secret has never been rotated. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.is_expired | Boolean | The Secret has expired. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.last_rotation | UnixMillis | Timestamp (Unix millis) of the last successful rotation. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.next_rotation | UnixMillis | Timestamp (Unix millis) when the next rotation is scheduled. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.expiration_time | UnixMillis | Timestamp (Unix millis) when the expiration will occur. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.is_rotation_enabled | Boolean | Indicates whether automatic rotation is enabled for this secret. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.owning_service | String | The name of the service associated with the secret. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.version | String | The secret version. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.status | XDM_CONST.IDENTITY_SECRET_STATUS | The secret status. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.replicas_count | Number | Number of secret replicas. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.kms_key | String | Id of the KMS key uses to encrypt the secret value. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.vault | String | Id of the vault that stores the secret. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.service_account | String | The associated service account. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.last_used | UnixMillis | Timestamp (Unix millis) of last usage. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.secret.accessible_service_scope | XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE | Service accessible via this secret type. | docs/xdm-schema/fields/target/user/secret.md
xdm.target.user.access_keys.id | String | The ID of the access key | docs/xdm-schema/fields/target/user/access-keys.md
xdm.target.user.access_keys.is_enabled | Boolean | The status of the access key. | docs/xdm-schema/fields/target/user/access-keys.md
xdm.target.user.access_keys.expiration | Timestamp | The expiration date for the access key, if applicable. | docs/xdm-schema/fields/target/user/access-keys.md
xdm.target.user.access_keys.last_used | Timestamp | The last date that the access key was used. | docs/xdm-schema/fields/target/user/access-keys.md
xdm.target.user.access_statistics.services | Number | Total amount of services the identity has access to. | docs/xdm-schema/fields/target/user/access-statistics.md
xdm.target.user.access_statistics.resources | Number | Total amount of resources the identity has access to. | docs/xdm-schema/fields/target/user/access-statistics.md
xdm.target.user.access_statistics.sensitive_data | Number | Total amount of assets with sensitive data the identity has access to. | docs/xdm-schema/fields/target/user/access-statistics.md
xdm.target.user.key_management.created_by | String | The key management creator's name. | docs/xdm-schema/fields/target/user/key-management.md
xdm.target.user.key_management.last_modified | UnixMillis | Last modification time. | docs/xdm-schema/fields/target/user/key-management.md
xdm.target.user.key_management.last_modified_by | String | The last identity to modify this key management. | docs/xdm-schema/fields/target/user/key-management.md
xdm.target.location.country | String | The country of the target host (auto-enriched field). | docs/xdm-schema/fields/target/location.md
xdm.target.location.city | String | The city of the target host (auto-enriched field). | docs/xdm-schema/fields/target/location.md
xdm.target.location.continent | String | The continent of the target host (auto-enriched field). | docs/xdm-schema/fields/target/location.md
xdm.target.location.region | String | The region of the target host (auto-enriched field). | docs/xdm-schema/fields/target/location.md
xdm.target.location.latitude | Float | Latitude coordinate of the target host's location (auto-enriched field). | docs/xdm-schema/fields/target/location.md
xdm.target.location.longitude | Float | Longitude coordinate of the target host's location (auto-enriched field). | docs/xdm-schema/fields/target/location.md
xdm.target.location.timezone | String | Timezone in Continent/City format of the target host (auto-enriched field). | docs/xdm-schema/fields/target/location.md
xdm.target.process.name | String | The name of the target process. | docs/xdm-schema/fields/target/process.md
xdm.target.process.pid | Number | The ID of the target process, provided by the operating system. | docs/xdm-schema/fields/target/process.md
xdm.target.process.identifier | String | The unique ID of the target process, provided by the agent. | docs/xdm-schema/fields/target/process.md
xdm.target.process.command_line | String | The command line that the target process is executing. | docs/xdm-schema/fields/target/process.md
xdm.target.process.causality_id | String | The ID of the root process that triggered the chain that the target process is a part of. | docs/xdm-schema/fields/target/process.md
xdm.target.process.parent_id | String | The ID of the direct parent process that triggered the target process. | docs/xdm-schema/fields/target/process.md
xdm.target.process.integrity_level | Number | The mode of operation level in which the target process is running. | docs/xdm-schema/fields/target/process.md
xdm.target.process.thread_id | Number | The thread ID of the target process. | docs/xdm-schema/fields/target/process.md
xdm.target.process.is_injected | Boolean | Whether the target process's thread/activity is executed via process injection. | docs/xdm-schema/fields/target/process.md
xdm.target.process.container_id | String | ID of the container that is running the target process. | docs/xdm-schema/fields/target/process.md
xdm.target.process.executable.filename | String | The file name of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.path | String | The file path of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.directory | String | The file directory of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.extension | String | The file extension of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.file_type | String | The file type of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.md5 | MD5 | The MD5 hash signature for the target process executable content. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.sha256 | SHA256 | The SHA256 hash signature for the target process executable content. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.is_signed | Boolean | Whether the loaded module of the target process executable is signed. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.signer | String | The signer of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.signature_status | XDM_CONST.SIGNATURE_STATUS | The signature status of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.size | Number | Size in bytes of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.last_modified | UnixMillis | The last modified time (millisecs) of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.metadata_change_time | UnixMillis | The metadata last modification time (millisecs) of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.owner_id | Number | The owner id of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.owner_name | String | The owner name of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.group_id | Number | The group id of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.group_name | String | The group name of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.volume_path | String | The path identifies the file's precise location in the volume. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.contributors | Json | Git contributors and their last commit time of the target process executable. | docs/xdm-schema/fields/target/process/executable.md
xdm.target.process.executable.permissions.owner | String | The user permissions of the the file. | docs/xdm-schema/fields/target/process/executable/permissions.md
xdm.target.process.executable.permissions.group | String | The group permissions of the the file. | docs/xdm-schema/fields/target/process/executable/permissions.md
xdm.target.process.executable.permissions.others | String | The other permissions of the the file. | docs/xdm-schema/fields/target/process/executable/permissions.md
xdm.target.process.executable.position.start.line | Number | The start line number | docs/xdm-schema/fields/target/process/executable/position/start.md
xdm.target.process.executable.position.start.character | Number | The start character number in the line | docs/xdm-schema/fields/target/process/executable/position/start.md
xdm.target.process.executable.position.end.line | Number | The end line number | docs/xdm-schema/fields/target/process/executable/position/end.md
xdm.target.process.executable.position.end.character | Number | The end character number in the line | docs/xdm-schema/fields/target/process/executable/position/end.md
xdm.target.application.name | String | The name of the target application. | docs/xdm-schema/fields/target/application.md
xdm.target.application.version | String | The version of the target application. | docs/xdm-schema/fields/target/application.md
xdm.target.application.publisher | String | The publisher (vendor/company) of the target application. | docs/xdm-schema/fields/target/application.md
xdm.target.application.installation_timestamp | String | The installation time of the target application. | docs/xdm-schema/fields/target/application.md
xdm.target.application.from_appstore | Boolean | Whether the target application was installed from an application store. | docs/xdm-schema/fields/target/application.md
xdm.target.application.bundle_id | String | The Bundle ID of the target application. | docs/xdm-schema/fields/target/application.md
xdm.target.asn.as_number | Number | The autonomous system number (ASN) of the target IP address (auto-enriched field). | docs/xdm-schema/fields/target/asn.md
xdm.target.asn.as_name | String | The autonomous system name of the target IP address (auto-enriched field). | docs/xdm-schema/fields/target/asn.md
xdm.target.asn.isp | String | The autonomous system ISP name of the target IP address. | docs/xdm-schema/fields/target/asn.md
xdm.target.asn.domain | String | The autonomous system domain name of the target IP address | docs/xdm-schema/fields/target/asn.md
xdm.target.asn.is_proxy | Boolean | Indicates whether or not the the autonomous system of the target IP address is a proxy/VPN address (auto-enriched field). | docs/xdm-schema/fields/target/asn.md
xdm.target.cloud.provider | XDM_CONST.CLOUD_PROVIDER | The cloud provider. | docs/xdm-schema/fields/target/cloud.md
xdm.target.cloud.geo_region | String | The cloud provider's cloud geo region name. | docs/xdm-schema/fields/target/cloud.md
xdm.target.cloud.region | String | The cloud provider's cloud region name. | docs/xdm-schema/fields/target/cloud.md
xdm.target.cloud.zone | String | The cloud zone/sub region within a certain region in the cloud provider. | docs/xdm-schema/fields/target/cloud.md
xdm.target.cloud.project | String | The project name in which the log was reported. | docs/xdm-schema/fields/target/cloud.md
xdm.target.cloud.project_hierarchy | String | The project's parent folders / organization unit. | docs/xdm-schema/fields/target/cloud.md
xdm.target.cloud.project_id | String | The project id in which the log was reported. | docs/xdm-schema/fields/target/cloud.md
xdm.target.cloud.vpc_id | String | The VPC ID in which the cloud resource is located. | docs/xdm-schema/fields/target/cloud.md
xdm.target.cloud.service | XDM_CONST.CLOUD_SERVICE_TYPE | The cloud service name to which this cloud asset belongs to | docs/xdm-schema/fields/target/cloud.md
xdm.target.cloud.tags | Json | Extra identifying information related to the object | docs/xdm-schema/fields/target/cloud.md
xdm.target.cloud.function.id | String | A unique identifier of the function | docs/xdm-schema/fields/target/cloud/function.md
xdm.target.cloud.function.name | String | Function name | docs/xdm-schema/fields/target/cloud/function.md
xdm.target.cloud.function.version | String | Function version | docs/xdm-schema/fields/target/cloud/function.md
xdm.target.cloud.function.request_id | String | identifier of function invocation request | docs/xdm-schema/fields/target/cloud/function.md
xdm.target.cloud.function.runtime | String | function runtime provides a language-specific environment for the function to run | docs/xdm-schema/fields/target/cloud/function.md
xdm.target.cloud.function.arch | XDM_CONST.ARCH | The architecture {_of}. | docs/xdm-schema/fields/target/cloud/function.md
xdm.target.module.filename | String | The file name of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.path | String | The file path of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.directory | String | The file directory of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.extension | String | The file extension of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.file_type | String | The file type of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.md5 | MD5 | The MD5 hash signature for the target module (loaded, unloaded, etc.) content. | docs/xdm-schema/fields/target/module.md
xdm.target.module.sha256 | SHA256 | The SHA256 hash signature for the target module (loaded, unloaded, etc.) content. | docs/xdm-schema/fields/target/module.md
xdm.target.module.is_signed | Boolean | Whether the loaded module of the target module (loaded, unloaded, etc.) is signed. | docs/xdm-schema/fields/target/module.md
xdm.target.module.signer | String | The signer of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.signature_status | XDM_CONST.SIGNATURE_STATUS | The signature status of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.size | Number | Size in bytes of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.last_modified | UnixMillis | The last modified time (millisecs) of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.metadata_change_time | UnixMillis | The metadata last modification time (millisecs) of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.owner_id | Number | The owner id of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.owner_name | String | The owner name of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.group_id | Number | The group id of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.group_name | String | The group name of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.volume_path | String | The path identifies the file's precise location in the volume. | docs/xdm-schema/fields/target/module.md
xdm.target.module.contributors | Json | Git contributors and their last commit time of the target module (loaded, unloaded, etc.). | docs/xdm-schema/fields/target/module.md
xdm.target.module.permissions.owner | String | The user permissions of the the file. | docs/xdm-schema/fields/target/module/permissions.md
xdm.target.module.permissions.group | String | The group permissions of the the file. | docs/xdm-schema/fields/target/module/permissions.md
xdm.target.module.permissions.others | String | The other permissions of the the file. | docs/xdm-schema/fields/target/module/permissions.md
xdm.target.module.position.start.line | Number | The start line number | docs/xdm-schema/fields/target/module/position/start.md
xdm.target.module.position.start.character | Number | The start character number in the line | docs/xdm-schema/fields/target/module/position/start.md
xdm.target.module.position.end.line | Number | The end line number | docs/xdm-schema/fields/target/module/position/end.md
xdm.target.module.position.end.character | Number | The end character number in the line | docs/xdm-schema/fields/target/module/position/end.md
xdm.target.registry.key | String | The registry key that is associated with the operation, normalized to standard root key naming conventions. | docs/xdm-schema/fields/target/registry.md
xdm.target.registry.value | String | The registry value that is associated with the operation. Registry values are similar to files in file systems. | docs/xdm-schema/fields/target/registry.md
xdm.target.registry.value_type | XDM_CONST.REGISTRY_VALUE_TYPE | The registry value type. | docs/xdm-schema/fields/target/registry.md
xdm.target.registry.data | String | The data stored in the registry value. | docs/xdm-schema/fields/target/registry.md
xdm.target.registry_before.key | String | The registry key before the action that is associated with the operation, normalized to standard root key naming conventions. | docs/xdm-schema/fields/target/registry-before.md
xdm.target.registry_before.value | String | The registry value before the action that is associated with the operation. Registry values are similar to files in file systems. | docs/xdm-schema/fields/target/registry-before.md
xdm.target.registry_before.value_type | XDM_CONST.REGISTRY_VALUE_TYPE | The registry value type before the action. | docs/xdm-schema/fields/target/registry-before.md
xdm.target.registry_before.data | String | The data stored in the registry value before the action. | docs/xdm-schema/fields/target/registry-before.md
xdm.target.file.filename | String | The file name of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.path | String | The file path of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.directory | String | The file directory of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.extension | String | The file extension of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.file_type | String | The file type of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.md5 | MD5 | The MD5 hash signature for the file that has been created, modified, or deleted content. | docs/xdm-schema/fields/target/file.md
xdm.target.file.sha256 | SHA256 | The SHA256 hash signature for the file that has been created, modified, or deleted content. | docs/xdm-schema/fields/target/file.md
xdm.target.file.is_signed | Boolean | Whether the loaded module of the file that has been created, modified, or deleted is signed. | docs/xdm-schema/fields/target/file.md
xdm.target.file.signer | String | The signer of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.signature_status | XDM_CONST.SIGNATURE_STATUS | The signature status of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.size | Number | Size in bytes of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.last_modified | UnixMillis | The last modified time (millisecs) of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.metadata_change_time | UnixMillis | The metadata last modification time (millisecs) of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.owner_id | Number | The owner id of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.owner_name | String | The owner name of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.group_id | Number | The group id of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.group_name | String | The group name of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.volume_path | String | The path identifies the file's precise location in the volume. | docs/xdm-schema/fields/target/file.md
xdm.target.file.contributors | Json | Git contributors and their last commit time of the file that has been created, modified, or deleted. | docs/xdm-schema/fields/target/file.md
xdm.target.file.permissions.owner | String | The user permissions of the the file. | docs/xdm-schema/fields/target/file/permissions.md
xdm.target.file.permissions.group | String | The group permissions of the the file. | docs/xdm-schema/fields/target/file/permissions.md
xdm.target.file.permissions.others | String | The other permissions of the the file. | docs/xdm-schema/fields/target/file/permissions.md
xdm.target.file.position.start.line | Number | The start line number | docs/xdm-schema/fields/target/file/position/start.md
xdm.target.file.position.start.character | Number | The start character number in the line | docs/xdm-schema/fields/target/file/position/start.md
xdm.target.file.position.end.line | Number | The end line number | docs/xdm-schema/fields/target/file/position/end.md
xdm.target.file.position.end.character | Number | The end character number in the line | docs/xdm-schema/fields/target/file/position/end.md
xdm.target.file_before.filename | String | The file name of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.path | String | The file path of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.directory | String | The file directory of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.extension | String | The file extension of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.file_type | String | The file type of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.md5 | MD5 | The MD5 hash signature for the file before the action content. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.sha256 | SHA256 | The SHA256 hash signature for the file before the action content. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.is_signed | Boolean | Whether the loaded module of the file before the action is signed. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.signer | String | The signer of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.signature_status | XDM_CONST.SIGNATURE_STATUS | The signature status of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.size | Number | Size in bytes of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.last_modified | UnixMillis | The last modified time (millisecs) of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.metadata_change_time | UnixMillis | The metadata last modification time (millisecs) of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.owner_id | Number | The owner id of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.owner_name | String | The owner name of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.group_id | Number | The group id of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.group_name | String | The group name of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.volume_path | String | The path identifies the file's precise location in the volume. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.contributors | Json | Git contributors and their last commit time of the file before the action. | docs/xdm-schema/fields/target/file-before.md
xdm.target.file_before.permissions.owner | String | The user permissions of the the file. | docs/xdm-schema/fields/target/file-before/permissions.md
xdm.target.file_before.permissions.group | String | The group permissions of the the file. | docs/xdm-schema/fields/target/file-before/permissions.md
xdm.target.file_before.permissions.others | String | The other permissions of the the file. | docs/xdm-schema/fields/target/file-before/permissions.md
xdm.target.file_before.position.start.line | Number | The start line number | docs/xdm-schema/fields/target/file-before/position/start.md
xdm.target.file_before.position.start.character | Number | The start character number in the line | docs/xdm-schema/fields/target/file-before/position/start.md
xdm.target.file_before.position.end.line | Number | The end line number | docs/xdm-schema/fields/target/file-before/position/end.md
xdm.target.file_before.position.end.character | Number | The end character number in the line | docs/xdm-schema/fields/target/file-before/position/end.md
xdm.target.resource.id | String | The resource ID. | docs/xdm-schema/fields/target/resource.md
xdm.target.resource.name | String | The resource name. | docs/xdm-schema/fields/target/resource.md
xdm.target.resource.parent_id | String | The ID of the owner of the audited resource. | docs/xdm-schema/fields/target/resource.md
xdm.target.resource.type | String | The resource type. | docs/xdm-schema/fields/target/resource.md
xdm.target.resource.sub_type | String | The resource subtype. | docs/xdm-schema/fields/target/resource.md
xdm.target.resource.value | String | The value of the audited resource. | docs/xdm-schema/fields/target/resource.md
xdm.target.resource_before.id | String | The resource ID before the activity. | docs/xdm-schema/fields/target/resource-before.md
xdm.target.resource_before.name | String | The resource name before the activity. | docs/xdm-schema/fields/target/resource-before.md
xdm.target.resource_before.parent_id | String | The ID of the owner of the audited resource before the activity. | docs/xdm-schema/fields/target/resource-before.md
xdm.target.resource_before.type | String | The resource type before the activity. | docs/xdm-schema/fields/target/resource-before.md
xdm.target.resource_before.sub_type | String | The resource subtype before the activity. | docs/xdm-schema/fields/target/resource-before.md
xdm.target.resource_before.value | String | The value of the audited resource before the activity. | docs/xdm-schema/fields/target/resource-before.md
xdm.target.virtualization.script_name | String | The name of the script or automation component that executed the command referenced in the event. | docs/xdm-schema/fields/target/virtualization.md
xdm.target.virtualization.data_center.name | String | The name of the data center associated with the event. | docs/xdm-schema/fields/target/virtualization/data-center.md
xdm.target.virtualization.data_store.name | String | The name of the data store associated with the event. | docs/xdm-schema/fields/target/virtualization/data-store.md
xdm.target.virtualization.data_store.uuid | String | The unique identifier (UUID) of the data store associated with the event. | docs/xdm-schema/fields/target/virtualization/data-store.md
xdm.target.virtualization.task.name | String | The name of the task associated with the event. | docs/xdm-schema/fields/target/virtualization/task.md
xdm.target.virtualization.task.id | String | The unique identifier of the task associated with the event. | docs/xdm-schema/fields/target/virtualization/task.md
xdm.target.virtualization.vm.hostname | String | The host name of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.os_family | XDM_CONST.OS_FAMILY | The operating system of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.os | String | The specific operating system of the virtual machine, including version. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.os_distribution | XDM_CONST.OS_FAMILY | The operating system distribution of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.os_release | String | The operating system distro release of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.fqdn | String | The fully-qualified domain name (FQDN) of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.device_category | String | The device category of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.device_model | String | The device model of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.device_id | String | The unique device ID of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.ipv4_addresses | IPv4 | The IPv4 addresses of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.ipv6_addresses | IPv6 | The IPv6 addresses of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.ipv4_public_addresses | IPv4 | The IPv4 public addresses of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.ipv6_public_addresses | IPv6 | The IPv6 public addresses of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.mac_addresses | String | The MAC addresses of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.manufacturer | String | The device manufacturer of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.hardware_uuid | String | The unique hardware manufacturing ID of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.boot_time | Timestamp | The last known start up time of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.image | String | The image/runtime name/ID of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.memory | Number | The memory capacity size in bytes of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.state | XDM_CONST.HOST_STATE_TYPE | The state of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.target.virtualization.vm.found_in_vm_image | Boolean | Whether a finding present on of the virtual machine. | docs/xdm-schema/fields/target/virtualization/vm.md
xdm.observer.vendor | String | The vendor of the observing device/agent (auto-enriched field). | docs/xdm-schema/fields/observer.md
xdm.observer.product | String | The product name of the observing device/agent (auto-enriched field). | docs/xdm-schema/fields/observer.md
xdm.observer.type | String | The type of the observing device/agent. | docs/xdm-schema/fields/observer.md
xdm.observer.version | String | The version of the observing device/agent. | docs/xdm-schema/fields/observer.md
xdm.observer.content_version | String | The content version of the observing device/agent. | docs/xdm-schema/fields/observer.md
xdm.observer.unique_identifier | String | The unique identifier of the observing device/agent. | docs/xdm-schema/fields/observer.md
xdm.observer.name | String | The name of the observing device. Can be a host name, domain name, etc. | docs/xdm-schema/fields/observer.md
xdm.observer.action | String | The action that the observer performed related to the activity. | docs/xdm-schema/fields/observer.md
xdm.observer.sub_type | String | The sub type of the observing device/agent | docs/xdm-schema/fields/observer.md
xdm.alert.category | XDM_CONST.THREAT_CATEGORY | The threat category. Use https://docs.paloaltonetworks.com/pan-os/10-2/pan-os-admin/threat-prevention/threat-signatures.html for standardization | docs/xdm-schema/fields/alert.md
xdm.alert.subcategory | String | The threat subcategory. | docs/xdm-schema/fields/alert.md
xdm.alert.severity | String | The severity of the threat. | docs/xdm-schema/fields/alert.md
xdm.alert.name | String | The name of the threat. | docs/xdm-schema/fields/alert.md
xdm.alert.description | String | The description of the threat. | docs/xdm-schema/fields/alert.md
xdm.alert.mitre_tactics | XDM_CONST.MITRE_TACTIC | The threat tactics represent the 'why' of an ATT\&CK technique or sub-technique. It is the adversary's tactical goal: the reason for performing an action. | docs/xdm-schema/fields/alert.md
xdm.alert.mitre_techniques | XDM_CONST.MITRE_TECHNIQUE | The threat techniques represent 'how' an adversary achieves a tactical goal by performing an action. For example, an adversary may dump credentials to achieve credential access. | docs/xdm-schema/fields/alert.md
xdm.alert.original_threat_id | String | The threat ID as received from the source. | docs/xdm-schema/fields/alert.md
xdm.alert.original_threat_name | String | The threat's name as received from the source. | docs/xdm-schema/fields/alert.md
xdm.alert.original_alert_id | String | The specific alert ID, the instance of the threat, as received from the source. | docs/xdm-schema/fields/alert.md
xdm.alert.risks | String | A collection of potential risks, vulnerabilities, or suspicions that are associated with this alert or event. | docs/xdm-schema/fields/alert.md
xdm.alert.source_url | URL | Link to the original alert in the 3rd party datasource. | docs/xdm-schema/fields/alert.md
xdm.alert.status | XDM_CONST.ALERT_STATUS | Current status of the alert. | docs/xdm-schema/fields/alert.md
xdm.network.session_id | String | Session ID. | docs/xdm-schema/fields/network.md
xdm.network.ip_protocol | XDM_CONST.IP_PROTOCOL | The transport layer in the OSI model. Also known as IP Protocol. | docs/xdm-schema/fields/network.md
xdm.network.protocol_layers | String | The network protocols arranged by layers where the highest layer is last. For example, \[IP, TCP, TLS, HTTP, INSTAGRAM]. | docs/xdm-schema/fields/network.md
xdm.network.application_protocol | String | Layer 7 (application) in the OSI model. Use https://applipedia.paloaltonetworks.com/ for app standardization. | docs/xdm-schema/fields/network.md
xdm.network.application_protocol_category | String | The category of the Layer 7 (application) protocol. Use https://applipedia.paloaltonetworks.com/ for app standardization. | docs/xdm-schema/fields/network.md
xdm.network.application_protocol_subcategory | String | The subcategory of the Layer 7 (application) protocol. Use https://applipedia.paloaltonetworks.com/ for app standardization. | docs/xdm-schema/fields/network.md
xdm.network.rule | String | The name or ID of the rule by which the observer decided to act. | docs/xdm-schema/fields/network.md
xdm.network.icmp.type | Number | The ICMP type. | docs/xdm-schema/fields/network/icmp.md
xdm.network.icmp.code | Number | The ICMP code. | docs/xdm-schema/fields/network/icmp.md
xdm.network.dhcp.ciaddr | IPv4 | The client IP address. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.yiaddr | IPv4 | Your IP address. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.siaddr | IPv4 | The IP address of the next bootstrap server. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.giaddr | IPv4 | The relay agent IP address. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.chaddr | String | The client hardware address. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.sname | String | The server name from which the client wishes to boot. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.message_type | XDM_CONST.DHCP_MESSAGE_TYPE | The DHCP message type. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.lease | Number | The lease time in seconds. See RFC2132, section 9.2. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.client_hostname | String | The client hostname. See RFC2132, section 3.14. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.requested_address | String | The requested IP address. See RFC2132, section 9.1. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.dns_server | String | The domain name server. DHCP option 6, See RFC2132. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dhcp.wins_server | String | The NetBIOS name server. DHCP option 44. See RFC2132. | docs/xdm-schema/fields/network/dhcp.md
xdm.network.dns.is_response | Boolean | Whether the event is a DNS response. See QR field from RFC1035. | docs/xdm-schema/fields/network/dns.md
xdm.network.dns.opcode | Number | The DNS OpCode used to specify the type of DNS query (e.g. QUERY, IQUERY, STATUS, etc.). | docs/xdm-schema/fields/network/dns.md
xdm.network.dns.authoritative | Boolean | Other DNS header flags. See RFC1035, section 4.1.1. | docs/xdm-schema/fields/network/dns.md
xdm.network.dns.is_truncated | Boolean | Whether the DNS response is truncated. | docs/xdm-schema/fields/network/dns.md
xdm.network.dns.response_code | XDM_CONST.DNS_RESPONSE_CODE | Response code. See RCODE from RFC1035. | docs/xdm-schema/fields/network/dns.md
xdm.network.dns.dns_question.name | String | The domain name. | docs/xdm-schema/fields/network/dns/dns-question.md
xdm.network.dns.dns_question.type | XDM_CONST.DNS_RECORD_TYPE | The code specifying the type of query. | docs/xdm-schema/fields/network/dns/dns-question.md
xdm.network.dns.dns_question.class | Number | The code specifying the class of the query. | docs/xdm-schema/fields/network/dns/dns-question.md
xdm.network.dns.dns_resource_record.name | String | The domain name. | docs/xdm-schema/fields/network/dns/dns-resource-record.md
xdm.network.dns.dns_resource_record.type | XDM_CONST.DNS_RECORD_TYPE | The code specifying the type of query. | docs/xdm-schema/fields/network/dns/dns-resource-record.md
xdm.network.dns.dns_resource_record.class | Number | The code specifying the class of the query. | docs/xdm-schema/fields/network/dns/dns-resource-record.md
xdm.network.dns.dns_resource_record.value | String | The payload or response to the DNS question. | docs/xdm-schema/fields/network/dns/dns-resource-record.md
xdm.network.http.path | String | The HTTP path. | docs/xdm-schema/fields/network/http.md
xdm.network.http.browser | String | The browser from which the HTTP request originated. | docs/xdm-schema/fields/network/http.md
xdm.network.http.domain | String | The domain this HTTP request is accessing. | docs/xdm-schema/fields/network/http.md
xdm.network.http.tld | String | The top level domain that this HTTP request is accessing. | docs/xdm-schema/fields/network/http.md
xdm.network.http.url | String | The URL address of this HTTP request. | docs/xdm-schema/fields/network/http.md
xdm.network.http.url_category | XDM_CONST.URL_CATEGORY | The URL category. See https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA10g000000Cm5hCAC | docs/xdm-schema/fields/network/http.md
xdm.network.http.referrer | String | The HTTP request referrer address. | docs/xdm-schema/fields/network/http.md
xdm.network.http.method | XDM_CONST.HTTP_METHOD | The HTTP method that this request is using. | docs/xdm-schema/fields/network/http.md
xdm.network.http.content_type | String | The content type of this HTTP request. | docs/xdm-schema/fields/network/http.md
xdm.network.http.response_code | XDM_CONST.HTTP_RSP_CODE | The HTTP request response code. | docs/xdm-schema/fields/network/http.md
xdm.network.http.version | Float | The HTTP version in use. | docs/xdm-schema/fields/network/http.md
xdm.network.http.request.content_type | String | The content type of this HTTP request. | docs/xdm-schema/fields/network/http/request.md
xdm.network.http.request.method | XDM_CONST.HTTP_METHOD | The HTTP method that this request is using. | docs/xdm-schema/fields/network/http/request.md
xdm.network.http.request.user_agent | String | The user agent from which this request originated. | docs/xdm-schema/fields/network/http/request.md
xdm.network.http.request.client_type | String | The HTTP client type. | docs/xdm-schema/fields/network/http/request.md
xdm.network.http.request.headers.name | String | The HTTP header name. | docs/xdm-schema/fields/network/http/request/headers.md
xdm.network.http.request.headers.value | String | The HTTP header value. | docs/xdm-schema/fields/network/http/request/headers.md
xdm.network.http.request.headers.value_samples | String | A sample of the http header value. | docs/xdm-schema/fields/network/http/request/headers.md
xdm.network.http.request.query_params.name | String | The HTTP query parameter name. | docs/xdm-schema/fields/network/http/request/query-params.md
xdm.network.http.request.query_params.value | String | The HTTP query parameter value. | docs/xdm-schema/fields/network/http/request/query-params.md
xdm.network.http.request.query_params.value_samples | String | A sample of the http query parameter value. | docs/xdm-schema/fields/network/http/request/query-params.md
xdm.network.http.response.content_type | String | The content type of this HTTP response | docs/xdm-schema/fields/network/http/response.md
xdm.network.http.response.method | XDM_CONST.HTTP_METHOD | The HTTP method that this request is using. | docs/xdm-schema/fields/network/http/response.md
xdm.network.http.response.status_code | XDM_CONST.HTTP_RSP_CODE | Response status code. | docs/xdm-schema/fields/network/http/response.md
xdm.network.http.response.headers.name | String | The HTTP header name. | docs/xdm-schema/fields/network/http/response/headers.md
xdm.network.http.response.headers.value | String | The HTTP header value. | docs/xdm-schema/fields/network/http/response/headers.md
xdm.network.http.response.headers.value_samples | String | A sample of the http header value. | docs/xdm-schema/fields/network/http/response/headers.md
xdm.network.http.http_header.header | String | The HTTP header name. | docs/xdm-schema/fields/network/http/http-header.md
xdm.network.http.http_header.value | String | The HTTP header value. | docs/xdm-schema/fields/network/http/http-header.md
xdm.network.tls.client_ja3 | String | The JA3 hash from the Client Hello packet. | docs/xdm-schema/fields/network/tls.md
xdm.network.tls.server_name | String | The host name of the server to which the client is connecting. | docs/xdm-schema/fields/network/tls.md
xdm.network.tls.server_ja3 | String | The JA3 hash from Server Hello packet. | docs/xdm-schema/fields/network/tls.md
xdm.network.tls.cipher | String | The Cipher used during the connection. | docs/xdm-schema/fields/network/tls.md
xdm.network.tls.protocol_version | String | The TLS version. | docs/xdm-schema/fields/network/tls.md
xdm.network.tls.is_enabled | Boolean | Is TLS enabled. | docs/xdm-schema/fields/network/tls.md
xdm.network.tls.client_certificate.version | String | The version of the client certificate. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.subject | String | The subject of the client certificate. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.issuer | String | The issuer of the client certificate. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.serial | String | Unique identifier assigned to the certificate when it is issued. Used to distinguish the certificate from other certificates issued by the same certificate authority. The serial number is usually a positive integer encoded as an ASN.1 INTEGER value. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.md5 | MD5 | The MD5 hash of the client certificate. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.sha256 | SHA256 | The SHA256 hash of the client certificate. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.sha1 | String | The SHA-1 hash of the client certificate. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.id | String | The UUID hash of the client certificate | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.not_before | UnixMillis | Indicates when the client certificate is first valid. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.not_after | UnixMillis | Indicates when the client certificate is no longer valid. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.algorithm | String | The algorithm of the client certificate. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.public_key_bits | Number | The size of the certificate public key space in bits. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.formatted_issuer_org | String | A formatted version of the certificate issuer organization. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.classifications | String | A set of cryptographic health checks performed for each certificate. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.is_expired | Boolean | This field indicates whether or not the certificate has expired. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.owner_type | String | The type of object holding this cert. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.owner_name | String | The name of object holding this cert. | docs/xdm-schema/fields/network/tls/client-certificate.md
xdm.network.tls.client_certificate.subject_details.org | String | The organization for the certificate subject. | docs/xdm-schema/fields/network/tls/client-certificate/subject-details.md
xdm.network.tls.client_certificate.subject_details.org_unit | String | The organizational unit for the certificate subject. | docs/xdm-schema/fields/network/tls/client-certificate/subject-details.md
xdm.network.tls.client_certificate.subject_details.country | String | The country code associated with the certificate subject. | docs/xdm-schema/fields/network/tls/client-certificate/subject-details.md
xdm.network.tls.client_certificate.subject_details.alternative_names | String | Additional host names for an SSL certificate. | docs/xdm-schema/fields/network/tls/client-certificate/subject-details.md
xdm.network.tls.client_certificate.issuer_details.name | String | The name for the certificate issuer. | docs/xdm-schema/fields/network/tls/client-certificate/issuer-details.md
xdm.network.tls.client_certificate.issuer_details.org | String | The organization for the certificate issuer. | docs/xdm-schema/fields/network/tls/client-certificate/issuer-details.md
xdm.network.tls.client_certificate.issuer_details.org_unit | String | The organizational unit for the certificate issuer. | docs/xdm-schema/fields/network/tls/client-certificate/issuer-details.md
xdm.network.tls.client_certificate.issuer_details.country | String | The country code associated with the certificate issuer. | docs/xdm-schema/fields/network/tls/client-certificate/issuer-details.md
xdm.network.tls.server_certificate.version | String | The version of the server certificate. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.subject | String | The subject of the server certificate. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.issuer | String | The issuer of the server certificate. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.serial | String | Unique identifier assigned to the certificate when it is issued. Used to distinguish the certificate from other certificates issued by the same certificate authority. The serial number is usually a positive integer encoded as an ASN.1 INTEGER value. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.md5 | MD5 | The MD5 hash of the server certificate. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.sha256 | SHA256 | The SHA256 hash of the server certificate. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.sha1 | String | The SHA-1 hash of the server certificate. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.id | String | The UUID hash of the server certificate | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.not_before | UnixMillis | Indicates when the server certificate is first valid. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.not_after | UnixMillis | Indicates when the server certificate is no longer valid. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.algorithm | String | The algorithm of the server certificate. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.public_key_bits | Number | The size of the certificate public key space in bits. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.formatted_issuer_org | String | A formatted version of the certificate issuer organization. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.classifications | String | A set of cryptographic health checks performed for each certificate. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.is_expired | Boolean | This field indicates whether or not the certificate has expired. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.owner_type | String | The type of object holding this cert. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.owner_name | String | The name of object holding this cert. | docs/xdm-schema/fields/network/tls/server-certificate.md
xdm.network.tls.server_certificate.subject_details.org | String | The organization for the certificate subject. | docs/xdm-schema/fields/network/tls/server-certificate/subject-details.md
xdm.network.tls.server_certificate.subject_details.org_unit | String | The organizational unit for the certificate subject. | docs/xdm-schema/fields/network/tls/server-certificate/subject-details.md
xdm.network.tls.server_certificate.subject_details.country | String | The country code associated with the certificate subject. | docs/xdm-schema/fields/network/tls/server-certificate/subject-details.md
xdm.network.tls.server_certificate.subject_details.alternative_names | String | Additional host names for an SSL certificate. | docs/xdm-schema/fields/network/tls/server-certificate/subject-details.md
xdm.network.tls.server_certificate.issuer_details.name | String | The name for the certificate issuer. | docs/xdm-schema/fields/network/tls/server-certificate/issuer-details.md
xdm.network.tls.server_certificate.issuer_details.org | String | The organization for the certificate issuer. | docs/xdm-schema/fields/network/tls/server-certificate/issuer-details.md
xdm.network.tls.server_certificate.issuer_details.org_unit | String | The organizational unit for the certificate issuer. | docs/xdm-schema/fields/network/tls/server-certificate/issuer-details.md
xdm.network.tls.server_certificate.issuer_details.country | String | The country code associated with the certificate issuer. | docs/xdm-schema/fields/network/tls/server-certificate/issuer-details.md
xdm.network.dcerpc.operation | XDM_CONST.DCERPC_OPERATION | The RPC operation used. A combination of UUID and OpNum. | docs/xdm-schema/fields/network/dcerpc.md
xdm.network.dcerpc.interface_uuid | String | The UUID of the RPC interface used. | docs/xdm-schema/fields/network/dcerpc.md
xdm.network.dcerpc.opnum | Number | The RPC operation number used. | docs/xdm-schema/fields/network/dcerpc.md
xdm.network.dcerpc.svcctl_buffer | String | The buffer sent via SMB svcctl MSRPC Interface. | docs/xdm-schema/fields/network/dcerpc.md
xdm.network.ldap.operation | XDM_CONST.LDAP_OPERATION | The LDAP operation type. | docs/xdm-schema/fields/network/ldap.md
xdm.network.ldap.scope | XDM_CONST.LDAP_SCOPE | The search scope in which this operation is performed. | docs/xdm-schema/fields/network/ldap.md
xdm.network.ldap.filter | String | The filter defining the criteria used to identify entries in search requests. | docs/xdm-schema/fields/network/ldap.md
xdm.network.ldap.attributes | String | The search attributes related to the operation. | docs/xdm-schema/fields/network/ldap.md
xdm.network.ldap.returned_entries | Number | The number of result entries returned by the operation. | docs/xdm-schema/fields/network/ldap.md
xdm.network.ldap.bind_auth_type | XDM_CONST.LDAP_BIND_AUTH_TYPE | The authentication type used for the bind operation. | docs/xdm-schema/fields/network/ldap.md
xdm.network.vpn.allocated_ipv4 | IPv4 | The IPv4 address that is allocated to the source by the VPN server. | docs/xdm-schema/fields/network/vpn.md
xdm.network.vpn.allocated_ipv6 | IPv6 | The IPv6 address that is allocated to the source by the VPN server. | docs/xdm-schema/fields/network/vpn.md
xdm.network.browser.brand | String | The brand of the browser. | docs/xdm-schema/fields/network/browser.md
xdm.network.browser.identifier | String | A unique identifier of the browser device. | docs/xdm-schema/fields/network/browser.md
xdm.network.browser.device_groups_names | String | The names of the device groups the browser device belongs to. | docs/xdm-schema/fields/network/browser.md
xdm.network.browser.tab.url | URL | The URL of the browser tab in which the activity occurred. | docs/xdm-schema/fields/network/browser/tab.md
xdm.network.browser.frame.url | URL | The URL of the browser frame in which the activity occurred. | docs/xdm-schema/fields/network/browser/frame.md
xdm.network.browser.policy.action | String | The browser policy action taken for the activity. | docs/xdm-schema/fields/network/browser/policy.md
xdm.auth.service | String | The authentication service name. | docs/xdm-schema/fields/auth.md
xdm.auth.auth_method | String | Detected authentication method. Results could be none, form based authentication (e.g. user ID and password), or a single-sign on method. | docs/xdm-schema/fields/auth.md
xdm.auth.privilege_level | XDM_CONST.PRIVILEGE_LEVEL | The privilege level. | docs/xdm-schema/fields/auth.md
xdm.auth.is_mfa_needed | Boolean | Whether multi-factor authentication was needed in this authentication attempt. | docs/xdm-schema/fields/auth.md
xdm.auth.kerberos_tgt.msg_type | XDM_CONST.KERBEROS_MSG_TYPE | Kerberos 5 message type assigned numbers. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.spn_type | XDM_CONST.KERBEROS_PRINCIPAL_TYPE | The type of the requested service principal. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.spn_values | String | The service names being requested. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.cname_type | XDM_CONST.KERBEROS_PRINCIPAL_TYPE | The client principal type. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.cname_values | String | The client principal names being requested. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.kdc_options | XDM_CONST.KERBEROS_KDC_OPTION | The key distribution center options. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.ticket_expiration | Number | The time remaining until the ticket expires in seconds. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.renew_ticket_expiration | Number | The time remaining until the ticket renewal expires in seconds. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.encryption_type | XDM_CONST.KERBEROS_ENCRYPTION_TYPE | The encryption type. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.padata_type | XDM_CONST.KERBEROS_PA_TYPE | Pre-authentication data types. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.padata_prefix | String | Pre-authentication data that contains a PA-PAC-REQUEST structure. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.ticket_prefix | String | The prefix of the service principal's ticket. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgt.error_code | XDM_CONST.KERBEROS_ERROR_CODE | Kerberos error code. | docs/xdm-schema/fields/auth/kerberos-tgt.md
xdm.auth.kerberos_tgs.msg_type | XDM_CONST.KERBEROS_MSG_TYPE | Kerberos 5 message type assigned numbers. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.spn_type | XDM_CONST.KERBEROS_PRINCIPAL_TYPE | The type of the requested service principal. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.spn_values | String | The service names being requested. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.cname_type | XDM_CONST.KERBEROS_PRINCIPAL_TYPE | The client principal type. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.cname_values | String | The client principal names being requested. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.kdc_options | XDM_CONST.KERBEROS_KDC_OPTION | The key distribution center options. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.ticket_expiration | Number | The time remaining until the ticket expires in seconds. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.renew_ticket_expiration | Number | The time remaining until the ticket renewal expires in seconds. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.encryption_type | XDM_CONST.KERBEROS_ENCRYPTION_TYPE | The encryption type. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.padata_type | XDM_CONST.KERBEROS_PA_TYPE | Pre-authentication data types. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.padata_prefix | String | Pre-authentication data that contains a PA-PAC-REQUEST structure. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.ticket_prefix | String | The prefix of the service principal's ticket. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.kerberos_tgs.error_code | XDM_CONST.KERBEROS_ERROR_CODE | Kerberos error code. | docs/xdm-schema/fields/auth/kerberos-tgs.md
xdm.auth.ntlm.version | String | The NTLM protocol version. | docs/xdm-schema/fields/auth/ntlm.md
xdm.auth.ntlm.user_name | String | The user name provided by the client. | docs/xdm-schema/fields/auth/ntlm.md
xdm.auth.ntlm.hostname | String | The host name provided by the client. | docs/xdm-schema/fields/auth/ntlm.md
xdm.auth.ntlm.target | String | The NTLM target provided by the server. | docs/xdm-schema/fields/auth/ntlm.md
xdm.auth.ntlm.domain | String | The domain name provided by the server. | docs/xdm-schema/fields/auth/ntlm.md
xdm.auth.ntlm.dns_domain | String | The DNS domain name provided by the server. | docs/xdm-schema/fields/auth/ntlm.md
xdm.auth.ntlm.dns_hostname | String | The DNS host name name provided by the server. | docs/xdm-schema/fields/auth/ntlm.md
xdm.auth.ntlm.dns_three | String | The DNS three provided by the server. | docs/xdm-schema/fields/auth/ntlm.md
xdm.auth.ntlm.challenge | String | The NTLM challenge. | docs/xdm-schema/fields/auth/ntlm.md
xdm.auth.ntlm.ntproof | String | The proof that the client provided, encoded as Base64. | docs/xdm-schema/fields/auth/ntlm.md
xdm.auth.mfa.method | String | The method being used by the multi-factor authentication provider. | docs/xdm-schema/fields/auth/mfa.md
xdm.auth.mfa.provider | String | The multi-factor authentication provider. | docs/xdm-schema/fields/auth/mfa.md
xdm.auth.mfa.client_details | String | Additional information about the client, as reported by the the multi-factor authentication provider. | docs/xdm-schema/fields/auth/mfa.md
xdm.logon.type | XDM_CONST.LOGON_TYPE | A numeric value that indicates the type of logon session. See https://docs.microsoft.com/en-us/windows/win32/cimwin32prov/win32-logonsession. | docs/xdm-schema/fields/logon.md
xdm.logon.assigned_rights | XDM_CONST.LOGON_ASSIGNED_RIGHT | A list of assigned user rights. See https://docs.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/user-rights-assignment. | docs/xdm-schema/fields/logon.md
xdm.logon.logon_guid | String | The GUID of the logon request. | docs/xdm-schema/fields/logon.md
xdm.logon.is_elevated | Boolean | Whether the logon is elevated and has administrator privileges. | docs/xdm-schema/fields/logon.md
xdm.logon.is_virtual_account | Boolean | Whether the logon account is a virtual account. | docs/xdm-schema/fields/logon.md
xdm.logon.is_restricted_admin_mode | Boolean | Only populated for RemoteInteractive logon type sessions. Indicates whether the credentials provided were passed using Restricted Admin mode. | docs/xdm-schema/fields/logon.md
xdm.logon.impersonation_level | XDM_CONST.LOGON_IMPERSONATION_LEVEL | Impersonation is the ability of a thread to execute in a security context that is different from the context of the process that owns the thread. When running in the client's security context, the server 'is' the client, to some degree. See https://docs.microsoft.com/en-us/windows/win32/com/impersonation-levels | docs/xdm-schema/fields/logon.md
xdm.logon.package_name | String | The authentication package used. | docs/xdm-schema/fields/logon.md
xdm.logon.fingerprint | String | The authentication fingerprint. | docs/xdm-schema/fields/logon.md
xdm.database.connection_id | String | The ID of the connection to the database server. | docs/xdm-schema/fields/database.md
xdm.database.connection_flags | String | The flags regarding the client connection to the database server. | docs/xdm-schema/fields/database.md
xdm.database.operation | XDM_CONST.DB_OPERATION | The database operation name. | docs/xdm-schema/fields/database.md
xdm.database.name | String | The database name. | docs/xdm-schema/fields/database.md
xdm.database.schema | String | The schema context in which the action occurred. | docs/xdm-schema/fields/database.md
xdm.database.tables | String | The names of the tables used in the query. | docs/xdm-schema/fields/database.md
xdm.database.statement | String | The actual query. | docs/xdm-schema/fields/database.md
xdm.database.affected_rows | Number | The number of rows affected by the query. | docs/xdm-schema/fields/database.md
xdm.database.response_time | Number | The operation runtime in seconds. | docs/xdm-schema/fields/database.md
xdm.email.recipients | EmailAddress | A list of the recipients' addresses. | docs/xdm-schema/fields/email.md
xdm.email.recipients_names | String | A list of the recipients' names. | docs/xdm-schema/fields/email.md
xdm.email.subject | String | The subject line of the email. | docs/xdm-schema/fields/email.md
xdm.email.cc | EmailAddress | A list of 'cc' addresses. | docs/xdm-schema/fields/email.md
xdm.email.cc_names | String | A list of 'cc' names. | docs/xdm-schema/fields/email.md
xdm.email.bcc | EmailAddress | A list of 'bcc' addresses. | docs/xdm-schema/fields/email.md
xdm.email.bcc_names | String | A list of 'bcc' names. | docs/xdm-schema/fields/email.md
xdm.email.sender | EmailAddress | The sender address. Indicates the actual sender of the message if different from the value specified in the 'From' header (e.g., someone sending on behalf of another). Extracted from the 'Sender' header | docs/xdm-schema/fields/email.md
xdm.email.data | String | The actual message sent, encoded in UTF-8. | docs/xdm-schema/fields/email.md
xdm.email.mime | String | Information about how the message is to be displayed. | docs/xdm-schema/fields/email.md
xdm.email.return_path | String | The header that indicates where and how bounced emails will be processed. | docs/xdm-schema/fields/email.md
xdm.email.message_id | String | An identifier of the email, as generated by the sending mail system. | docs/xdm-schema/fields/email.md
xdm.email.delivery_timestamp | Timestamp | The time that the email was delivered. | docs/xdm-schema/fields/email.md
xdm.email.origination_timestamp | Timestamp | The time that the email was sent. | docs/xdm-schema/fields/email.md
xdm.email.sender_name | String | The sender name. Extracted from the 'Sender' header. The 'Sender' header specifies the mailbox of the agent responsible for actually sending the message on behalf of the author(s) | docs/xdm-schema/fields/email.md
xdm.email.detection_tags | String | Tags for detection, used in user interface classification and filtering. | docs/xdm-schema/fields/email.md
xdm.email.mailbox_owner | EmailAddress | Mail address of the mailbox from which the email was retrieved from. | docs/xdm-schema/fields/email.md
xdm.email.is_draft | Boolean | Indicates whether the email is a draft message. | docs/xdm-schema/fields/email.md
xdm.email.url_categories | String | Categories of classifications applied to the URL. | docs/xdm-schema/fields/email.md
xdm.email.conversation_id | String | Unique identifier of email thread (conversation). | docs/xdm-schema/fields/email.md
xdm.email.creation_time | UnixMillis | The time the email was sent. | docs/xdm-schema/fields/email.md
xdm.email.from_address | EmailAddress | The From address. Indicates the originator of the email as seen by the recipient. Extracted from the 'From' header | docs/xdm-schema/fields/email.md
xdm.email.from_name | String | The From name. Extracted from the 'From' header. The 'From' header identifies the author(s) of the message — the person(s) or system(s) who wrote the message. | docs/xdm-schema/fields/email.md
xdm.email.normalized_urls | URL | A list of normalized URLs. | docs/xdm-schema/fields/email.md
xdm.email.attachment.filename | String | The file name of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.path | String | The file path of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.directory | String | The file directory of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.extension | String | The file extension of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.file_type | String | The file type of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.md5 | MD5 | The MD5 hash signature for the email attachment content. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.sha256 | SHA256 | The SHA256 hash signature for the email attachment content. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.is_signed | Boolean | Whether the loaded module of the email attachment is signed. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.signer | String | The signer of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.signature_status | XDM_CONST.SIGNATURE_STATUS | The signature status of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.size | Number | Size in bytes of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.last_modified | UnixMillis | The last modified time (millisecs) of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.metadata_change_time | UnixMillis | The metadata last modification time (millisecs) of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.owner_id | Number | The owner id of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.owner_name | String | The owner name of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.group_id | Number | The group id of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.group_name | String | The group name of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.volume_path | String | The path identifies the file's precise location in the volume. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.contributors | Json | Git contributors and their last commit time of the email attachment. | docs/xdm-schema/fields/email/attachment.md
xdm.email.attachment.permissions.owner | String | The user permissions of the the file. | docs/xdm-schema/fields/email/attachment/permissions.md
xdm.email.attachment.permissions.group | String | The group permissions of the the file. | docs/xdm-schema/fields/email/attachment/permissions.md
xdm.email.attachment.permissions.others | String | The other permissions of the the file. | docs/xdm-schema/fields/email/attachment/permissions.md
xdm.email.attachment.position.start.line | Number | The start line number | docs/xdm-schema/fields/email/attachment/position/start.md
xdm.email.attachment.position.start.character | Number | The start character number in the line | docs/xdm-schema/fields/email/attachment/position/start.md
xdm.email.attachment.position.end.line | Number | The end line number | docs/xdm-schema/fields/email/attachment/position/end.md
xdm.email.attachment.position.end.character | Number | The end character number in the line | docs/xdm-schema/fields/email/attachment/position/end.md
