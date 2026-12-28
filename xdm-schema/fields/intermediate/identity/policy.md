---
tags:
  - cortex-xsiam
---

# xdm.intermediate.identity.policy

The intermediate identity.

|           |                 |
| --------- | --------------- |
| Datatype  | Compound.Policy |
| Dataclass | Compound        |

## Field groups

* [`xdm.intermediate.identity.policy.security_properties`](policy/security-properties)

## Fields

#### `xdm.intermediate.identity.policy.is_empty`

|             |                  |
| ----------- | ---------------- |
| Description | Is policy empty. |
| Datatype    | Boolean          |
| Dataclass   | Scalar           |

#### `xdm.intermediate.identity.policy.number_of_users`

|             |                         |
| ----------- | ----------------------- |
| Description | Amount of user members. |
| Datatype    | Number                  |
| Dataclass   | Scalar                  |

#### `xdm.intermediate.identity.policy.number_of_groups`

|             |                          |
| ----------- | ------------------------ |
| Description | Amount of group members. |
| Datatype    | Number                   |
| Dataclass   | Scalar                   |

#### `xdm.intermediate.identity.policy.is_excessive`

|             |              |
| ----------- | ------------ |
| Description | Is excessive |
| Datatype    | Boolean      |
| Dataclass   | Scalar       |

#### `xdm.intermediate.identity.policy.guid`

|             |                                               |
| ----------- | --------------------------------------------- |
| Description | The unique GUID of the intermediate identity. |
| Datatype    | String                                        |
| Dataclass   | Scalar                                        |

#### `xdm.intermediate.identity.policy.description`

|             |                                |
| ----------- | ------------------------------ |
| Description | The description of the policy. |
| Datatype    | String                         |
| Dataclass   | Scalar                         |

#### `xdm.intermediate.identity.policy.owner`

|             |                          |
| ----------- | ------------------------ |
| Description | The owner of the policy. |
| Datatype    | String                   |
| Dataclass   | Scalar                   |

#### `xdm.intermediate.identity.policy.audit_account_logon_success`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | Indicates whether successful account logon attempts are audited. |
| Datatype    | Boolean                                                          |
| Dataclass   | Scalar                                                           |

#### `xdm.intermediate.identity.policy.audit_account_logon_failure`

|             |                                                              |
| ----------- | ------------------------------------------------------------ |
| Description | Indicates whether failed account logon attempts are audited. |
| Datatype    | Boolean                                                      |
| Dataclass   | Scalar                                                       |

#### `xdm.intermediate.identity.policy.is_lanman_hash_storage_disabled`

|             |                                                              |
| ----------- | ------------------------------------------------------------ |
| Description | Indicates whether storage of LAN Manager hashes is disabled. |
| Datatype    | Boolean                                                      |
| Dataclass   | Scalar                                                       |

#### `xdm.intermediate.identity.policy.is_ldap_signing_required`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | Indicates whether LDAP signing is required. |
| Datatype    | Boolean                                     |
| Dataclass   | Scalar                                      |

#### `xdm.intermediate.identity.policy.is_smb_server_signing_required`

|             |                                                   |
| ----------- | ------------------------------------------------- |
| Description | Indicates whether SMB server signing is required. |
| Datatype    | Boolean                                           |
| Dataclass   | Scalar                                            |

#### `xdm.intermediate.identity.policy.last_changed`

|             |                                                                          |
| ----------- | ------------------------------------------------------------------------ |
| Description | The timestamp of when the of the intermediate identity was last changed. |
| Datatype    | UnixMillis                                                               |
| Dataclass   | Scalar                                                                   |

#### `xdm.intermediate.identity.policy.creation_time`

|             |                                                |
| ----------- | ---------------------------------------------- |
| Description | The creation time of the intermediate identity |
| Datatype    | UnixMillis                                     |
| Dataclass   | Scalar                                         |
