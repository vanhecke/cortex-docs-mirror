# xdm.intermediate.user.secret

Path: XSIAM Data Model Schema > XDM Fields > xdm.intermediate > xdm.intermediate.user > xdm.intermediate.user.secret
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/intermediate/user/secret
Products: cortex-xsiam
The intermediate user.

|  |  |
| --- | --- |
| Datatype | Compound.Secret |
| Dataclass | Compound |

## Fields

#### `xdm.intermediate.user.secret.is_unrotated`

|  |  |
| --- | --- |
| Description | Indicates whether the secret has never been rotated. |
| Datatype | Boolean |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.is_expired`

|  |  |
| --- | --- |
| Description | The Secret has expired. |
| Datatype | Boolean |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.last_rotation`

|  |  |
| --- | --- |
| Description | Timestamp (Unix millis) of the last successful rotation. |
| Datatype | UnixMillis |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.next_rotation`

|  |  |
| --- | --- |
| Description | Timestamp (Unix millis) when the next rotation is scheduled. |
| Datatype | UnixMillis |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.expiration_time`

|  |  |
| --- | --- |
| Description | Timestamp (Unix millis) when the expiration will occur. |
| Datatype | UnixMillis |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.is_rotation_enabled`

|  |  |
| --- | --- |
| Description | Indicates whether automatic rotation is enabled for this secret. |
| Datatype | Boolean |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.owning_service`

|  |  |
| --- | --- |
| Description | The name of the service associated with the secret. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | bedrock.amazonaws.com |

#### `xdm.intermediate.user.secret.version`

|  |  |
| --- | --- |
| Description | The secret version. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.status`

|  |  |
| --- | --- |
| Description | The secret status. |
| Datatype | [`XDM_CONST.IDENTITY_SECRET_STATUS`](../../../consts/identity-secret-status.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.IDENTITY_SECRET_STATUS_INACTIVE, XDM_CONST.IDENTITY_SECRET_STATUS_ACTIVE, XDM_CONST.IDENTITY_SECRET_STATUS_EXPIRED |

#### `xdm.intermediate.user.secret.replicas_count`

|  |  |
| --- | --- |
| Description | Number of secret replicas. |
| Datatype | Number |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.kms_key`

|  |  |
| --- | --- |
| Description | Id of the KMS key uses to encrypt the secret value. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.vault`

|  |  |
| --- | --- |
| Description | Id of the vault that stores the secret. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.service_account`

|  |  |
| --- | --- |
| Description | The associated service account. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.last_used`

|  |  |
| --- | --- |
| Description | Timestamp (Unix millis) of last usage. |
| Datatype | UnixMillis |
| Dataclass | Scalar |

#### `xdm.intermediate.user.secret.accessible_service_scope`

|  |  |
| --- | --- |
| Description | Service accessible via this secret type. |
| Datatype | [`XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE`](../../../consts/identity-secret-service-scope.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE_ALL, XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE_BEDROCK, XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE_LOGS, XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE_CASSANDRA, XDM_CONST.IDENTITY_SECRET_SERVICE_SCOPE_CODECOMMIT |
