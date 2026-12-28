---
tags:
  - cortex-xsiam
---

# xdm.intermediate.identity

The intermediate identity.

|           |                   |
| --------- | ----------------- |
| Datatype  | Compound.Identity |
| Dataclass | Compound          |

## Field groups

* [`xdm.intermediate.identity.idp`](identity/idp)
* [`xdm.intermediate.identity.app_registration`](identity/app-registration)
* [`xdm.intermediate.identity.group`](identity/group)
* [`xdm.intermediate.identity.policy`](identity/policy)
* [`xdm.intermediate.identity.secret`](identity/secret)
* [`xdm.intermediate.identity.access_keys`](identity/access-keys)
* [`xdm.intermediate.identity.access_statistics`](identity/access-statistics)
* [`xdm.intermediate.identity.key_management`](identity/key-management)

## Fields

#### `xdm.intermediate.identity.user_type`

|             |                                                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------------------------------- |
| Description | The type of the intermediate identity.                                                                           |
| Datatype    | [`XDM_CONST.USER_TYPE`](../../consts/user-type)                                                                  |
| Dataclass   | Scalar                                                                                                           |
| Examples    | XDM\_CONST.USER\_TYPE\_REGULAR, XDM\_CONST.USER\_TYPE\_SERVICE\_ACCOUNT, XDM\_CONST.USER\_TYPE\_MACHINE\_ACCOUNT |

#### `xdm.intermediate.identity.identifier`

|             |                                                                                                           |
| ----------- | --------------------------------------------------------------------------------------------------------- |
| Description | The ID of the user, such as GUID, SID or any other ID that uniquely identifies the intermediate identity. |
| Datatype    | String                                                                                                    |
| Dataclass   | Scalar                                                                                                    |

#### `xdm.intermediate.identity.username`

|             |                                                                     |
| ----------- | ------------------------------------------------------------------- |
| Description | The user name used for identification of the intermediate identity. |
| Datatype    | String                                                              |
| Dataclass   | Scalar                                                              |

#### `xdm.intermediate.identity.first_name`

|             |                                              |
| ----------- | -------------------------------------------- |
| Description | The first name of the intermediate identity. |
| Datatype    | String                                       |
| Dataclass   | Scalar                                       |

#### `xdm.intermediate.identity.last_name`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | The last name of the intermediate identity. |
| Datatype    | String                                      |
| Dataclass   | Scalar                                      |

#### `xdm.intermediate.identity.middle_name`

|             |                                               |
| ----------- | --------------------------------------------- |
| Description | The middle name of the intermediate identity. |
| Datatype    | String                                        |
| Dataclass   | Scalar                                        |

#### `xdm.intermediate.identity.employee_id`

|             |                                               |
| ----------- | --------------------------------------------- |
| Description | The employee ID of the intermediate identity. |
| Datatype    | String                                        |
| Dataclass   | Scalar                                        |

#### `xdm.intermediate.identity.badge_id`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | The work badge ID of the intermediate identity. |
| Datatype    | String                                          |
| Dataclass   | Scalar                                          |

#### `xdm.intermediate.identity.ou`

|             |                                                     |
| ----------- | --------------------------------------------------- |
| Description | The organization unit of the intermediate identity. |
| Datatype    | String                                              |
| Dataclass   | Scalar                                              |

#### `xdm.intermediate.identity.title`

|             |                                              |
| ----------- | -------------------------------------------- |
| Description | The work title of the intermediate identity. |
| Datatype    | String                                       |
| Dataclass   | Scalar                                       |
| Examples    | Sr Staff Engineer Software                   |

#### `xdm.intermediate.identity.location`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | The work location of the intermediate identity. |
| Datatype    | String                                          |
| Dataclass   | Scalar                                          |
| Examples    | Office - Israel - Tel Aviv                      |

#### `xdm.intermediate.identity.employee_type`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | The employee type of the intermediate identity. |
| Datatype    | String                                          |
| Dataclass   | Scalar                                          |
| Examples    | EMPLOYEE, CONTRACTOR                            |

#### `xdm.intermediate.identity.domain`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | The domain to which the intermediate identity belongs. |
| Datatype    | String                                                 |
| Dataclass   | Scalar                                                 |

#### `xdm.intermediate.identity.full_domain_name`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | The full domain name to which the intermediate identity belongs. |
| Datatype    | String                                                           |
| Dataclass   | Scalar                                                           |
| Examples    | example.onmicrosoft.com                                          |

#### `xdm.intermediate.identity.clean_domain_name`

|             |                                                                   |
| ----------- | ----------------------------------------------------------------- |
| Description | The clean domain name to which the intermediate identity belongs. |
| Datatype    | String                                                            |
| Dataclass   | Scalar                                                            |
| Examples    | example.com                                                       |

#### `xdm.intermediate.identity.clean_trimmed_domain_name`

|             |                                                                           |
| ----------- | ------------------------------------------------------------------------- |
| Description | The clean trimmed domain name to which the intermediate identity belongs. |
| Datatype    | String                                                                    |
| Dataclass   | Scalar                                                                    |
| Examples    | example                                                                   |

#### `xdm.intermediate.identity.is_password_changeable`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | Whether the password of the intermediate identity is changeable. |
| Datatype    | Boolean                                                          |
| Dataclass   | Scalar                                                           |

#### `xdm.intermediate.identity.is_password_expired`

|             |                                                                |
| ----------- | -------------------------------------------------------------- |
| Description | Whether the password of the intermediate identity has expired. |
| Datatype    | Boolean                                                        |
| Dataclass   | Scalar                                                         |

#### `xdm.intermediate.identity.is_password_required`

|             |                                                                |
| ----------- | -------------------------------------------------------------- |
| Description | Whether the password of the intermediate identity is required. |
| Datatype    | Boolean                                                        |
| Dataclass   | Scalar                                                         |

#### `xdm.intermediate.identity.is_disabled`

|             |                                                |
| ----------- | ---------------------------------------------- |
| Description | Whether the intermediate identity is disabled. |
| Datatype    | Boolean                                        |
| Dataclass   | Scalar                                         |

#### `xdm.intermediate.identity.is_user_account_enabled`

|             |                                                            |
| ----------- | ---------------------------------------------------------- |
| Description | Whether the intermediate identity user account is enabled. |
| Datatype    | Boolean                                                    |
| Dataclass   | Scalar                                                     |

#### `xdm.intermediate.identity.groups`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | The groups to which the intermediate identity belongs. |
| Datatype    | String                                                 |
| Dataclass   | Array                                                  |

#### `xdm.intermediate.identity.roles`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | Current roles of the intermediate identity. |
| Datatype    | String                                      |
| Dataclass   | Array                                       |

#### `xdm.intermediate.identity.identity_type`

|             |                                                                                                                                                                                 |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The identity type of the intermediate identity (auto-enriched field).                                                                                                           |
| Datatype    | [`XDM_CONST.IDENTITY_TYPE`](../../consts/identity-type)                                                                                                                         |
| Dataclass   | Scalar                                                                                                                                                                          |
| Examples    | XDM\_CONST.IDENTITY\_TYPE\_MACHINE, XDM\_CONST.IDENTITY\_TYPE\_USER, XDM\_CONST.IDENTITY\_TYPE\_BUILTIN, XDM\_CONST.IDENTITY\_TYPE\_VIRTUAL, XDM\_CONST.IDENTITY\_TYPE\_UNKNOWN |

#### `xdm.intermediate.identity.netbios_domain`

|             |                                                                                                                                                                                                                 |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The subdomain of the intermediate identity's DNS domain name. See https://docs.microsoft.com/en-us/exchange/disjoint-namespace-scenarios-exchange-2013-help#dns-and-netbios-domain-names (auto-enriched field). |
| Datatype    | String                                                                                                                                                                                                          |
| Dataclass   | Scalar                                                                                                                                                                                                          |
| Examples    | mycompany                                                                                                                                                                                                       |

#### `xdm.intermediate.identity.sam_account_name`

|             |                                                                                                                                                            |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The logon name of the intermediate identity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#samaccountname (auto-enriched field). |
| Datatype    | String                                                                                                                                                     |
| Dataclass   | Scalar                                                                                                                                                     |
| Examples    | jondoe                                                                                                                                                     |

#### `xdm.intermediate.identity.upn`

|             |                                                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The principal name of the intermediate identity. See https://docs.microsoft.com/en-us/windows/win32/ad/naming-properties#userprincipalname (auto-enriched field). |
| Datatype    | String                                                                                                                                                            |
| Dataclass   | Scalar                                                                                                                                                            |
| Examples    | jon.doe@mycompany.com                                                                                                                                             |

#### `xdm.intermediate.identity.scope`

|             |                                                                                                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The scope of the intermediate identity (auto-enriched field).                                                                                                    |
| Datatype    | [`XDM_CONST.SCOPE_TYPE`](../../consts/scope-type)                                                                                                                |
| Dataclass   | Scalar                                                                                                                                                           |
| Examples    | XDM\_CONST.SCOPE\_TYPE\_LOCAL, XDM\_CONST.SCOPE\_TYPE\_DOMAIN, XDM\_CONST.SCOPE\_TYPE\_AZURE, XDM\_CONST.SCOPE\_TYPE\_MICROSOFT, XDM\_CONST.SCOPE\_TYPE\_UNKNOWN |

#### `xdm.intermediate.identity.dn`

|             |                                                      |
| ----------- | ---------------------------------------------------- |
| Description | The distinguished name of the intermediate identity. |
| Datatype    | String                                               |
| Dataclass   | Scalar                                               |

#### `xdm.intermediate.identity.service_principal_names`

|             |                                                                                       |
| ----------- | ------------------------------------------------------------------------------------- |
| Description | An array of Service Principal Names (SPNs) associated with the intermediate identity. |
| Datatype    | String                                                                                |
| Dataclass   | Array                                                                                 |

#### `xdm.intermediate.identity.os`

|             |                                                                                |
| ----------- | ------------------------------------------------------------------------------ |
| Description | The specific operating system of the intermediate identity, including version. |
| Datatype    | String                                                                         |
| Dataclass   | Scalar                                                                         |

#### `xdm.intermediate.identity.creation_time`

|             |                                                |
| ----------- | ---------------------------------------------- |
| Description | The creation time of the intermediate identity |
| Datatype    | UnixMillis                                     |
| Dataclass   | Scalar                                         |

#### `xdm.intermediate.identity.password_last_set`

|             |                                                                      |
| ----------- | -------------------------------------------------------------------- |
| Description | The time when password of the intermediate identity was last changed |
| Datatype    | UnixMillis                                                           |
| Dataclass   | Scalar                                                               |

#### `xdm.intermediate.identity.is_password_never_expire`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | Whether the password of the intermediate identity never expires. |
| Datatype    | Boolean                                                          |
| Dataclass   | Scalar                                                           |

#### `xdm.intermediate.identity.has_admin_permissions`

|             |                                                    |
| ----------- | -------------------------------------------------- |
| Description | Does the identity have administrative permissions. |
| Datatype    | Boolean                                            |
| Dataclass   | Scalar                                             |

#### `xdm.intermediate.identity.can_impersonate`

|             |                                                                                                                                            |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | Indicates whether the Azure Entra ID user can impersonate app registrations (This attribute is based on the actions assigned to the user). |
| Datatype    | Boolean                                                                                                                                    |
| Dataclass   | Scalar                                                                                                                                     |

#### `xdm.intermediate.identity.app_registrations_ids`

|             |                                                                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Description | List of Azure app registrations ids that the user owns.                                                                                  |
| Datatype    | String                                                                                                                                   |
| Dataclass   | Array                                                                                                                                    |
| Examples    | \["mj87tufnb3736dbcnjedid84hfnsdhsaos0sksksks898sdgtegwtwqgafdatsdg","1wsdcgtyh76656yhjui980oi98ijnndhd74hjfdkjkk8jdnssksw3jsjhddsw35t"] |

#### `xdm.intermediate.identity.email`

|             |                                                          |
| ----------- | -------------------------------------------------------- |
| Description | The email address of the identity (auto-enriched field). |
| Datatype    | String                                                   |
| Dataclass   | Scalar                                                   |
| Examples    | jon.doe@mycompany.com                                    |

#### `xdm.intermediate.identity.last_login`

|             |                        |
| ----------- | ---------------------- |
| Description | The time of last login |
| Datatype    | UnixMillis             |
| Dataclass   | Scalar                 |

#### `xdm.intermediate.identity.last_used`

|             |                        |
| ----------- | ---------------------- |
| Description | The time of last login |
| Datatype    | UnixMillis             |
| Dataclass   | Scalar                 |

#### `xdm.intermediate.identity.has_mfa`

|             |                                |
| ----------- | ------------------------------ |
| Description | Does the user have MFA enabled |
| Datatype    | Boolean                        |
| Dataclass   | Scalar                         |

#### `xdm.intermediate.identity.is_federated`

|             |                                    |
| ----------- | ---------------------------------- |
| Description | Whether the identity is federated. |
| Datatype    | Boolean                            |
| Dataclass   | Scalar                             |

#### `xdm.intermediate.identity.is_guest`

|             |                                |
| ----------- | ------------------------------ |
| Description | Whether the identity is guest. |
| Datatype    | Boolean                        |
| Dataclass   | Scalar                         |

#### `xdm.intermediate.identity.access_to_services`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | Which services this identity can access. |
| Datatype    | String                                   |
| Dataclass   | Array                                    |
| Examples    | S3, blob, GKE                            |

#### `xdm.intermediate.identity.number_of_roles`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | Number of roles the identity can assume. |
| Datatype    | Number                                   |
| Dataclass   | Scalar                                   |

#### `xdm.intermediate.identity.number_of_policies`

|             |                             |
| ----------- | --------------------------- |
| Description | Number of attached policies |
| Datatype    | Number                      |
| Dataclass   | Scalar                      |

#### `xdm.intermediate.identity.number_of_bounded_identities`

|             |                                                          |
| ----------- | -------------------------------------------------------- |
| Description | How many identities can assume this role or bound to it. |
| Datatype    | Number                                                   |
| Dataclass   | Scalar                                                   |

#### `xdm.intermediate.identity.account_access`

|             |                                                                                                                                                                                                                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The level of access that is granted to this identity.                                                                                                                                                                                                                                    |
| Datatype    | [`XDM_CONST.IDENTITY_ACCOUNT_ACCESS`](../../consts/identity-account-access)                                                                                                                                                                                                              |
| Dataclass   | Array                                                                                                                                                                                                                                                                                    |
| Examples    | XDM\_CONST.IDENTITY\_ACCOUNT\_ACCESS\_SAME\_ACCOUNT, XDM\_CONST.IDENTITY\_ACCOUNT\_ACCESS\_INTERNAL\_KNOWN, XDM\_CONST.IDENTITY\_ACCOUNT\_ACCESS\_INTERNAL\_UNKNOWN, XDM\_CONST.IDENTITY\_ACCOUNT\_ACCESS\_THIRD\_PARTY\_VENDOR, XDM\_CONST.IDENTITY\_ACCOUNT\_ACCESS\_EXTERNAL\_UNKNOWN |

#### `xdm.intermediate.identity.managing_identities_count`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | Number of identities who can manage this asset. |
| Datatype    | Number                                          |
| Dataclass   | Scalar                                          |

#### `xdm.intermediate.identity.last_managed_time`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The last time this asset was managed. |
| Datatype    | UnixMillis                            |
| Dataclass   | Scalar                                |

#### `xdm.intermediate.identity.sid`

|             |                                                             |
| ----------- | ----------------------------------------------------------- |
| Description | The Security Identifier (SID) of the intermediate identity. |
| Datatype    | String                                                      |
| Dataclass   | Scalar                                                      |

#### `xdm.intermediate.identity.guid`

|             |                                               |
| ----------- | --------------------------------------------- |
| Description | The unique GUID of the intermediate identity. |
| Datatype    | String                                        |
| Dataclass   | Scalar                                        |

#### `xdm.intermediate.identity.netbios`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The Legacy short domain/workgroup name |
| Datatype    | String                                 |
| Dataclass   | Scalar                                 |

#### `xdm.intermediate.identity.netbios_sam_account_name`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | The Logon name in netbios sam account name form |
| Datatype    | String                                          |
| Dataclass   | Scalar                                          |

#### `xdm.intermediate.identity.access_levels`

|             |                                                                                                                                                                                                                               |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The level of access that is granted to this identity                                                                                                                                                                          |
| Datatype    | [`XDM_CONST.IDENTITY_ACCESS_LEVEL`](../../consts/identity-access-level)                                                                                                                                                       |
| Dataclass   | Array                                                                                                                                                                                                                         |
| Examples    | XDM\_CONST.IDENTITY\_ACCESS\_LEVEL\_READ, XDM\_CONST.IDENTITY\_ACCESS\_LEVEL\_WRITE, XDM\_CONST.IDENTITY\_ACCESS\_LEVEL\_LIST, XDM\_CONST.IDENTITY\_ACCESS\_LEVEL\_CONFIG, XDM\_CONST.IDENTITY\_ACCESS\_LEVEL\_ADMINISTRATIVE |
