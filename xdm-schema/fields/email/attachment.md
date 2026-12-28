---
tags:
  - cortex-xsiam
---

# xdm.email.attachment

the email attachment

|           |                     |
| --------- | ------------------- |
| Datatype  | Compound.Attachment |
| Dataclass | Compound            |

## Field groups

* [`xdm.email.attachment.permissions`](attachment/permissions)
* [`xdm.email.attachment.position`](attachment/position)

## Fields

#### `xdm.email.attachment.filename`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The file name of the email attachment. |
| Datatype    | String                                 |
| Dataclass   | Scalar                                 |

#### `xdm.email.attachment.path`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The file path of the email attachment. |
| Datatype    | String                                 |
| Dataclass   | Scalar                                 |

#### `xdm.email.attachment.directory`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | The file directory of the email attachment. |
| Datatype    | String                                      |
| Dataclass   | Scalar                                      |

#### `xdm.email.attachment.extension`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | The file extension of the email attachment. |
| Datatype    | String                                      |
| Dataclass   | Scalar                                      |

#### `xdm.email.attachment.file_type`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The file type of the email attachment. |
| Datatype    | String                                 |
| Dataclass   | Scalar                                 |

#### `xdm.email.attachment.md5`

|             |                                                          |
| ----------- | -------------------------------------------------------- |
| Description | The MD5 hash signature for the email attachment content. |
| Datatype    | MD5                                                      |
| Dataclass   | Scalar                                                   |

#### `xdm.email.attachment.sha256`

|             |                                                             |
| ----------- | ----------------------------------------------------------- |
| Description | The SHA256 hash signature for the email attachment content. |
| Datatype    | SHA256                                                      |
| Dataclass   | Scalar                                                      |

#### `xdm.email.attachment.is_signed`

|             |                                                              |
| ----------- | ------------------------------------------------------------ |
| Description | Whether the loaded module of the email attachment is signed. |
| Datatype    | Boolean                                                      |
| Dataclass   | Scalar                                                       |
| Examples    | True                                                         |

#### `xdm.email.attachment.signer`

|             |                                     |
| ----------- | ----------------------------------- |
| Description | The signer of the email attachment. |
| Datatype    | String                              |
| Dataclass   | Scalar                              |
| Examples    | Microsoft Corporation               |

#### `xdm.email.attachment.signature_status`

|             |                                                                                                                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | The signature status of the email attachment.                                                                                                                                        |
| Datatype    | [`XDM_CONST.SIGNATURE_STATUS`](../../consts/signature-status)                                                                                                                        |
| Dataclass   | Scalar                                                                                                                                                                               |
| Examples    | XDM\_CONST.SIGNATURE\_STATUS\_UNSIGNED, XDM\_CONST.SIGNATURE\_STATUS\_SIGNED\_INVALID, XDM\_CONST.SIGNATURE\_STATUS\_SIGNED\_VERIFIED, XDM\_CONST.SIGNATURE\_STATUS\_STATUS\_UNKNOWN |

#### `xdm.email.attachment.size`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | Size in bytes of the email attachment. |
| Datatype    | Number                                 |
| Dataclass   | Scalar                                 |
| Unit        | Bytes                                  |

#### `xdm.email.attachment.last_modified`

|             |                                                             |
| ----------- | ----------------------------------------------------------- |
| Description | The last modified time (millisecs) of the email attachment. |
| Datatype    | UnixMillis                                                  |
| Dataclass   | Scalar                                                      |
| Examples    | 1716549375886                                               |

#### `xdm.email.attachment.metadata_change_time`

|             |                                                                          |
| ----------- | ------------------------------------------------------------------------ |
| Description | The metadata last modification time (millisecs) of the email attachment. |
| Datatype    | UnixMillis                                                               |
| Dataclass   | Scalar                                                                   |
| Examples    | 1716549375886                                                            |

#### `xdm.email.attachment.owner_id`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The owner id of the email attachment. |
| Datatype    | Number                                |
| Dataclass   | Scalar                                |
| Examples    | 123456789                             |

#### `xdm.email.attachment.owner_name`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | The owner name of the email attachment. |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |
| Examples    | admin                                   |

#### `xdm.email.attachment.group_id`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The group id of the email attachment. |
| Datatype    | Number                                |
| Dataclass   | Scalar                                |
| Examples    | 123456789                             |

#### `xdm.email.attachment.group_name`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | The group name of the email attachment. |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |
| Examples    | all                                     |

#### `xdm.email.attachment.volume_path`

|             |                                                                |
| ----------- | -------------------------------------------------------------- |
| Description | The path identifies the file's precise location in the volume. |
| Datatype    | String                                                         |
| Dataclass   | Scalar                                                         |
| Examples    | /etc/shadow/sec.txt                                            |

#### `xdm.email.attachment.contributors`

|             |                                                                      |
| ----------- | -------------------------------------------------------------------- |
| Description | Git contributors and their last commit time of the email attachment. |
| Datatype    | Json                                                                 |
| Dataclass   | Array                                                                |
| Examples    | \['{"name": "gmark", "last\_commit\_time": 1699110852}']             |
