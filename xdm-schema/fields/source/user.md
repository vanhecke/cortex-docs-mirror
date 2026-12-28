---
tags:
  - cortex-xsiam
---

# xdm.source.user

The user who initiated the activity.

|           |               |
| --------- | ------------- |
| Datatype  | Compound.User |
| Dataclass | Compound      |

## Field groups

* [`xdm.source.user.idp`](user/idp)
* [`xdm.source.user.app_registration`](user/app-registration)
* [`xdm.source.user.group`](user/group)
* [`xdm.source.user.policy`](user/policy)
* [`xdm.source.user.secret`](user/secret)
* [`xdm.source.user.access_keys`](user/access-keys)
* [`xdm.source.user.access_statistics`](user/access-statistics)
* [`xdm.source.user.key_management`](user/key-management)

## Fields

#### `xdm.source.user.user_type`

|             |                                                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------------------------------- |
| Description | The type of the user who initiated the activity.                                                                 |
| Datatype    | [`XDM_CONST.USER_TYPE`](../../consts/user-type)                                                                  |
| Dataclass   | Scalar                                                                                                           |
| Examples    | XDM\_CONST.USER\_TYPE\_REGULAR, XDM\_CONST.USER\_TYPE\_SERVICE\_ACCOUNT, XDM\_CONST.USER\_TYPE\_MACHINE\_ACCOUNT |

#### `xdm.source.user.identifier`

|             |                                                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------------------------- |
| Description | The ID of the user, such as GUID, SID or any other ID that uniquely identifies the user who initiated the activity. |
| Datatype    | String                                                                                                              |
| Dataclass   | Scalar                                                                                                              |

#### `xdm.source.user.username`

|             |                                                                               |
| ----------- | ----------------------------------------------------------------------------- |
| Description | The user name used for identification of the user who initiated the activity. |
| Datatype    | String                                                                        |
| Dataclass   | Scalar                                                                        |

#### `xdm.source.user.first_name`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | The first name of the user who initiated the activity. |
| Datatype    | String                                                 |
| Dataclass   | Scalar                                                 |

#### `xdm.source.user.last_name`

|             |                                                       |
| ----------- | ----------------------------------------------------- |
| Description | The last name of the user who initiated the activity. |
| Datatype    | String                                                |
| Dataclass   | Scalar                                                |

#### `xdm.source.user.middle_name`

|             |                                                         |
| ----------- | ------------------------------------------------------- |
| Description | The middle name of the user who initiated the activity. |
| Datatype    | String                                                  |
| Dataclass   | Scalar                                                  |

#### `xdm.source.user.employee_id`

|             |                                                         |
| ----------- | ------------------------------------------------------- |
| Description | The employee ID of the user who initiated the activity. |
| Datatype    | String                                                  |
| Dataclass   | Scalar                                                  |

#### `xdm.source.user.badge_id`

|             |                                                           |
| ----------- | --------------------------------------------------------- |
| Description | The work badge ID of the user who initiated the activity. |
| Datatype    | String                                                    |
| Dataclass   | Scalar                                                    |

#### `xdm.source.user.ou`

|             |                                                               |
| ----------- | ------------------------------------------------------------- |
| Description | The organization unit of the user who initiated the activity. |
| Datatype    | String                                                        |
| Dataclass   | Scalar                                                        |

#### `xdm.source.user.title`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | The work title of the user who initiated the activity. |
| Datatype    | String                                                 |
| Dataclass   | Scalar                                                 |
| Examples    | Sr Staff Engineer Software                             |

#### `xdm.source.user.location`

|             |                                                           |
| ----------- | --------------------------------------------------------- |
| Description | The work location of the user who initiated the activity. |
| Datatype    | String                                                    |
| Dataclass   | Scalar                                                    |
| Examples    | Office - Israel - Tel Aviv                                |

#### `xdm.source.user.employee_type`

|             |                                                           |
| ----------- | --------------------------------------------------------- |
| Description | The employee type of the user who initiated the activity. |
| Datatype    | String                                                    |
| Dataclass   | Scalar                                                    |
| Examples    | EMPLOYEE, CONTRACTOR                                      |

#### `xdm.source.user.domain`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | The domain to which the user who initiated the activity belongs. |
| Datatype    | String                                                           |
| Dataclass   | Scalar                                                           |

#### `xdm.source.user.full_domain_name`

|             |                                                                            |
| ----------- | -------------------------------------------------------------------------- |
| Description | The full domain name to which the user who initiated the activity belongs. |
| Datatype    | String                                                                     |
| Dataclass   | Scalar                                                                     |
| Examples    | example.onmicrosoft.com                                                    |

#### `xdm.source.user.clean_domain_name`

|             |                                                                             |
| ----------- | --------------------------------------------------------------------------- |
| Description | The clean domain name to which the user who initiated the activity belongs. |
| Datatype    | String                                                                      |
| Dataclass   | Scalar                                                                      |
| Examples    | example.com                                                                 |

#### `xdm.source.user.clean_trimmed_domain_name`

|             |                                                                                     |
| ----------- | ----------------------------------------------------------------------------------- |
| Description | The clean trimmed domain name to which the user who initiated the activity belongs. |
| Datatype    | String                                                                              |
| Dataclass   | Scalar                                                                              |
| Examples    | example                                                                             |

#### `xdm.source.user.is_password_changeable`

|             |                                                                            |
| ----------- | -------------------------------------------------------------------------- |
| Description | Whether the password of the user who initiated the activity is changeable. |
| Datatype    | Boolean                                                                    |
| Dataclass   | Scalar                                                                     |

#### `xdm.source.user.is_password_expired`

|             |                                                                          |
| ----------- | ------------------------------------------------------------------------ |
| Description | Whether the password of the user who initiated the activity has expired. |
| Datatype    | Boolean                                                                  |
| Dataclass   | Scalar                                                                   |

#### `xdm.source.user.is_password_required`

|             |                                                                          |
| ----------- | ------------------------------------------------------------------------ |
| Description | Whether the password of the user who initiated the activity is required. |
| Datatype    | Boolean                                                                  |
| Dataclass   | Scalar                                                                   |

#### `xdm.source.user.is_disabled`

|             |                                                          |
| ----------- | -------------------------------------------------------- |
| Description | Whether the user who initiated the activity is disabled. |
| Datatype    | Boolean                                                  |
| Dataclass   | Scalar                                                   |

#### `xdm.source.user.is_user_account_enabled`

|             |                                                                      |
| ----------- | -------------------------------------------------------------------- |
| Description | Whether the user who initiated the activity user account is enabled. |
| Datatype    | Boolean                                                              |
| Dataclass   | Scalar                                                               |

#### `xdm.source.user.groups`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | The groups to which the user who initiated the activity belongs. |
| Datatype    | String                                                           |
| Dataclass   | Array                                                            |

#### `xdm.source.user.roles`

|             |                                                       |
| ----------- | ----------------------------------------------------- |
| Description | Current roles of the user who initiated the activity. |
| Datatype    | String                                                |
| Dataclass   | Array                                                 |

#### `xdm.source.user.identity_type`

|             |                                                                                                                                                                                 |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The identity type of the user who initiated the activity (auto-enriched field).                                                                                                 |
| Datatype    | [`XDM_CONST.IDENTITY_TYPE`](../../consts/identity-type)                                                                                                                         |
| Dataclass   | Scalar                                                                                                                                                                          |
| Examples    | XDM\_CONST.IDENTITY\_TYPE\_MACHINE, XDM\_CONST.IDENTITY\_TYPE\_USER, XDM\_CONST.IDENTITY\_TYPE\_BUILTIN, XDM\_CONST.IDENTITY\_TYPE\_VIRTUAL, XDM\_CONST.IDENTITY\_TYPE\_UNKNOWN |

#### `xdm.source.user.netbios_domain`

|             |                                                                                                                                                                                                                           |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The subdomain of the user who initiated the activity's DNS domain name. See https://docs.microsoft.com/en-us/exchange/disjoint-namespace-scenarios-exchange-2013-help#dns-and-netbios-domain-names (auto-enriched field). |
| Datatype    | String                                                                                                                                                                                                                    |
| Dataclass   | Scalar                                                                                                                                                                                                                    |
| Examples    | mycompany                                                                                                                                                                                                                 |

#### `xdm.source.user.sam_account_name`

|             |                                                                                                                                                                      |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The logon name of the user who initiated the activity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#samaccountname (auto-enriched field). |
| Datatype    | String                                                                                                                                                               |
| Dataclass   | Scalar                                                                                                                                                               |
| Examples    | jondoe                                                                                                                                                               |

#### `xdm.source.user.upn`

|             |                                                                                                                                                                             |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The principal name of the user who initiated the activity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#userprincipalname (auto-enriched field). |
| Datatype    | String                                                                                                                                                                      |
| Dataclass   | Scalar                                                                                                                                                                      |
| Examples    | jon.doe@mycompany.com                                                                                                                                                       |

#### `xdm.source.user.scope`

|             |                                                                                                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The scope of the user who initiated the activity (auto-enriched field).                                                                                          |
| Datatype    | [`XDM_CONST.SCOPE_TYPE`](../../consts/scope-type)                                                                                                                |
| Dataclass   | Scalar                                                                                                                                                           |
| Examples    | XDM\_CONST.SCOPE\_TYPE\_LOCAL, XDM\_CONST.SCOPE\_TYPE\_DOMAIN, XDM\_CONST.SCOPE\_TYPE\_AZURE, XDM\_CONST.SCOPE\_TYPE\_MICROSOFT, XDM\_CONST.SCOPE\_TYPE\_UNKNOWN |

#### `xdm.source.user.dn`

|             |                                                                |
| ----------- | -------------------------------------------------------------- |
| Description | The distinguished name of the user who initiated the activity. |
| Datatype    | String                                                         |
| Dataclass   | Scalar                                                         |

#### `xdm.source.user.service_principal_names`

|             |                                                                                                 |
| ----------- | ----------------------------------------------------------------------------------------------- |
| Description | An array of Service Principal Names (SPNs) associated with the user who initiated the activity. |
| Datatype    | String                                                                                          |
| Dataclass   | Array                                                                                           |

#### `xdm.source.user.os`

|             |                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------- |
| Description | The specific operating system of the user who initiated the activity, including version. |
| Datatype    | String                                                                                   |
| Dataclass   | Scalar                                                                                   |

#### `xdm.source.user.creation_time`

|             |                                                          |
| ----------- | -------------------------------------------------------- |
| Description | The creation time of the user who initiated the activity |
| Datatype    | UnixMillis                                               |
| Dataclass   | Scalar                                                   |

#### `xdm.source.user.password_last_set`

|             |                                                                                |
| ----------- | ------------------------------------------------------------------------------ |
| Description | The time when password of the user who initiated the activity was last changed |
| Datatype    | UnixMillis                                                                     |
| Dataclass   | Scalar                                                                         |

#### `xdm.source.user.is_password_never_expire`

|             |                                                                            |
| ----------- | -------------------------------------------------------------------------- |
| Description | Whether the password of the user who initiated the activity never expires. |
| Datatype    | Boolean                                                                    |
| Dataclass   | Scalar                                                                     |

#### `xdm.source.user.has_admin_permissions`

|             |                                                    |
| ----------- | -------------------------------------------------- |
| Description | Does the identity have administrative permissions. |
| Datatype    | Boolean                                            |
| Dataclass   | Scalar                                             |

#### `xdm.source.user.can_impersonate`

|             |                                                                                                                                            |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | Indicates whether the Azure Entra ID user can impersonate app registrations (This attribute is based on the actions assigned to the user). |
| Datatype    | Boolean                                                                                                                                    |
| Dataclass   | Scalar                                                                                                                                     |

#### `xdm.source.user.app_registrations_ids`

|             |                                                                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Description | List of Azure app registrations ids that the user owns.                                                                                  |
| Datatype    | String                                                                                                                                   |
| Dataclass   | Array                                                                                                                                    |
| Examples    | \["mj87tufnb3736dbcnjedid84hfnsdhsaos0sksksks898sdgtegwtwqgafdatsdg","1wsdcgtyh76656yhjui980oi98ijnndhd74hjfdkjkk8jdnssksw3jsjhddsw35t"] |

#### `xdm.source.user.email`

|             |                                                          |
| ----------- | -------------------------------------------------------- |
| Description | The email address of the identity (auto-enriched field). |
| Datatype    | String                                                   |
| Dataclass   | Scalar                                                   |
| Examples    | jon.doe@mycompany.com                                    |

#### `xdm.source.user.last_login`

|             |                        |
| ----------- | ---------------------- |
| Description | The time of last login |
| Datatype    | UnixMillis             |
| Dataclass   | Scalar                 |

#### `xdm.source.user.last_used`

|             |                        |
| ----------- | ---------------------- |
| Description | The time of last login |
| Datatype    | UnixMillis             |
| Dataclass   | Scalar                 |

#### `xdm.source.user.has_mfa`

|             |                                |
| ----------- | ------------------------------ |
| Description | Does the user have MFA enabled |
| Datatype    | Boolean                        |
| Dataclass   | Scalar                         |

#### `xdm.source.user.is_federated`

|             |                                    |
| ----------- | ---------------------------------- |
| Description | Whether the identity is federated. |
| Datatype    | Boolean                            |
| Dataclass   | Scalar                             |

#### `xdm.source.user.is_guest`

|             |                                |
| ----------- | ------------------------------ |
| Description | Whether the identity is guest. |
| Datatype    | Boolean                        |
| Dataclass   | Scalar                         |

#### `xdm.source.user.access_to_services`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | Which services this identity can access. |
| Datatype    | String                                   |
| Dataclass   | Array                                    |
| Examples    | S3, blob, GKE                            |

#### `xdm.source.user.number_of_roles`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | Number of roles the identity can assume. |
| Datatype    | Number                                   |
| Dataclass   | Scalar                                   |

#### `xdm.source.user.number_of_policies`

|             |                             |
| ----------- | --------------------------- |
| Description | Number of attached policies |
| Datatype    | Number                      |
| Dataclass   | Scalar                      |

#### `xdm.source.user.number_of_bounded_identities`

|             |                                                          |
| ----------- | -------------------------------------------------------- |
| Description | How many identities can assume this role or bound to it. |
| Datatype    | Number                                                   |
| Dataclass   | Scalar                                                   |

#### `xdm.source.user.account_access`

|             |                                                                                                                                                                                                                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The level of access that is granted to this identity.                                                                                                                                                                                                                                    |
| Datatype    | [`XDM_CONST.IDENTITY_ACCOUNT_ACCESS`](../../consts/identity-account-access)                                                                                                                                                                                                              |
| Dataclass   | Array                                                                                                                                                                                                                                                                                    |
| Examples    | XDM\_CONST.IDENTITY\_ACCOUNT\_ACCESS\_SAME\_ACCOUNT, XDM\_CONST.IDENTITY\_ACCOUNT\_ACCESS\_INTERNAL\_KNOWN, XDM\_CONST.IDENTITY\_ACCOUNT\_ACCESS\_INTERNAL\_UNKNOWN, XDM\_CONST.IDENTITY\_ACCOUNT\_ACCESS\_THIRD\_PARTY\_VENDOR, XDM\_CONST.IDENTITY\_ACCOUNT\_ACCESS\_EXTERNAL\_UNKNOWN |

#### `xdm.source.user.managing_identities_count`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | Number of identities who can manage this asset. |
| Datatype    | Number                                          |
| Dataclass   | Scalar                                          |

#### `xdm.source.user.last_managed_time`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The last time this asset was managed. |
| Datatype    | UnixMillis                            |
| Dataclass   | Scalar                                |

#### `xdm.source.user.sid`

|             |                                                                       |
| ----------- | --------------------------------------------------------------------- |
| Description | The Security Identifier (SID) of the user who initiated the activity. |
| Datatype    | String                                                                |
| Dataclass   | Scalar                                                                |

#### `xdm.source.user.guid`

|             |                                                         |
| ----------- | ------------------------------------------------------- |
| Description | The unique GUID of the user who initiated the activity. |
| Datatype    | String                                                  |
| Dataclass   | Scalar                                                  |

#### `xdm.source.user.netbios`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The Legacy short domain/workgroup name |
| Datatype    | String                                 |
| Dataclass   | Scalar                                 |

#### `xdm.source.user.netbios_sam_account_name`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | The Logon name in netbios sam account name form |
| Datatype    | String                                          |
| Dataclass   | Scalar                                          |

#### `xdm.source.user.access_levels`

|             |                                                                                                                                                                                                                               |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The level of access that is granted to this identity                                                                                                                                                                          |
| Datatype    | [`XDM_CONST.IDENTITY_ACCESS_LEVEL`](../../consts/identity-access-level)                                                                                                                                                       |
| Dataclass   | Array                                                                                                                                                                                                                         |
| Examples    | XDM\_CONST.IDENTITY\_ACCESS\_LEVEL\_READ, XDM\_CONST.IDENTITY\_ACCESS\_LEVEL\_WRITE, XDM\_CONST.IDENTITY\_ACCESS\_LEVEL\_LIST, XDM\_CONST.IDENTITY\_ACCESS\_LEVEL\_CONFIG, XDM\_CONST.IDENTITY\_ACCESS\_LEVEL\_ADMINISTRATIVE |
