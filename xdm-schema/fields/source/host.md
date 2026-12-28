---
tags:
  - cortex-xsiam
---

# xdm.source.host

The source host that initiated the activity.

|           |               |
| --------- | ------------- |
| Datatype  | Compound.Host |
| Dataclass | Compound      |

## Fields

#### `xdm.source.host.hostname`

|             |                                                               |
| ----------- | ------------------------------------------------------------- |
| Description | The host name of the source host that initiated the activity. |
| Datatype    | String                                                        |
| Dataclass   | Scalar                                                        |

#### `xdm.source.host.os_family`

|             |                                                                                                                                                        |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | The operating system of the source host that initiated the activity.                                                                                   |
| Datatype    | [`XDM_CONST.OS_FAMILY`](../../consts/os-family)                                                                                                        |
| Dataclass   | Scalar                                                                                                                                                 |
| Examples    | XDM\_CONST.OS\_FAMILY\_WINDOWS, XDM\_CONST.OS\_FAMILY\_MACOS, XDM\_CONST.OS\_FAMILY\_LINUX, XDM\_CONST.OS\_FAMILY\_ANDROID, XDM\_CONST.OS\_FAMILY\_IOS |

#### `xdm.source.host.os`

|             |                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------ |
| Description | The specific operating system of the source host that initiated the activity, including version. |
| Datatype    | String                                                                                           |
| Dataclass   | Scalar                                                                                           |

#### `xdm.source.host.os_distribution`

|             |                                                                                                                                                        |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | The operating system distribution of the source host that initiated the activity.                                                                      |
| Datatype    | [`XDM_CONST.OS_FAMILY`](../../consts/os-family)                                                                                                        |
| Dataclass   | Scalar                                                                                                                                                 |
| Examples    | XDM\_CONST.OS\_FAMILY\_WINDOWS, XDM\_CONST.OS\_FAMILY\_MACOS, XDM\_CONST.OS\_FAMILY\_LINUX, XDM\_CONST.OS\_FAMILY\_ANDROID, XDM\_CONST.OS\_FAMILY\_IOS |

#### `xdm.source.host.os_release`

|             |                                                                                     |
| ----------- | ----------------------------------------------------------------------------------- |
| Description | The operating system distro release of the source host that initiated the activity. |
| Datatype    | String                                                                              |
| Dataclass   | Scalar                                                                              |
| Examples    | jammy                                                                               |

#### `xdm.source.host.fqdn`

|             |                                                                                        |
| ----------- | -------------------------------------------------------------------------------------- |
| Description | The fully-qualified domain name (FQDN) of the source host that initiated the activity. |
| Datatype    | String                                                                                 |
| Dataclass   | Scalar                                                                                 |

#### `xdm.source.host.device_category`

|             |                                                                     |
| ----------- | ------------------------------------------------------------------- |
| Description | The device category of the source host that initiated the activity. |
| Datatype    | String                                                              |
| Dataclass   | Scalar                                                              |
| Examples    | Infusion System, ATM Machine, Personal Computer, 3D Printer         |

#### `xdm.source.host.device_model`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | The device model of the source host that initiated the activity. |
| Datatype    | String                                                           |
| Dataclass   | Scalar                                                           |
| Examples    | iPad, PA-3200, ThinkPad E14, e2-highmem-8, t2.micro              |

#### `xdm.source.host.device_id`

|             |                                                                      |
| ----------- | -------------------------------------------------------------------- |
| Description | The unique device ID of the source host that initiated the activity. |
| Datatype    | String                                                               |
| Dataclass   | Scalar                                                               |

#### `xdm.source.host.ipv4_addresses`

|             |                                                                    |
| ----------- | ------------------------------------------------------------------ |
| Description | The IPv4 addresses of the source host that initiated the activity. |
| Datatype    | IPv4                                                               |
| Dataclass   | Array                                                              |

#### `xdm.source.host.ipv6_addresses`

|             |                                                                    |
| ----------- | ------------------------------------------------------------------ |
| Description | The IPv6 addresses of the source host that initiated the activity. |
| Datatype    | IPv6                                                               |
| Dataclass   | Array                                                              |

#### `xdm.source.host.ipv4_public_addresses`

|             |                                                                           |
| ----------- | ------------------------------------------------------------------------- |
| Description | The IPv4 public addresses of the source host that initiated the activity. |
| Datatype    | IPv4                                                                      |
| Dataclass   | Array                                                                     |

#### `xdm.source.host.ipv6_public_addresses`

|             |                                                                           |
| ----------- | ------------------------------------------------------------------------- |
| Description | The IPv6 public addresses of the source host that initiated the activity. |
| Datatype    | IPv6                                                                      |
| Dataclass   | Array                                                                     |

#### `xdm.source.host.mac_addresses`

|             |                                                                   |
| ----------- | ----------------------------------------------------------------- |
| Description | The MAC addresses of the source host that initiated the activity. |
| Datatype    | String                                                            |
| Dataclass   | Array                                                             |

#### `xdm.source.host.manufacturer`

|             |                                                                         |
| ----------- | ----------------------------------------------------------------------- |
| Description | The device manufacturer of the source host that initiated the activity. |
| Datatype    | String                                                                  |
| Dataclass   | Scalar                                                                  |

#### `xdm.source.host.hardware_uuid`

|             |                                                                                      |
| ----------- | ------------------------------------------------------------------------------------ |
| Description | The unique hardware manufacturing ID of the source host that initiated the activity. |
| Datatype    | String                                                                               |
| Dataclass   | Scalar                                                                               |

#### `xdm.source.host.boot_time`

|             |                                                                              |
| ----------- | ---------------------------------------------------------------------------- |
| Description | The last known start up time of the source host that initiated the activity. |
| Datatype    | Timestamp                                                                    |
| Dataclass   | Scalar                                                                       |

#### `xdm.source.host.image`

|             |                                                                           |
| ----------- | ------------------------------------------------------------------------- |
| Description | The image/runtime name/ID of the source host that initiated the activity. |
| Datatype    | String                                                                    |
| Dataclass   | Scalar                                                                    |
| Examples    | ami-19231, python3.9, nodejs14.x                                          |

#### `xdm.source.host.memory`

|             |                                                                                   |
| ----------- | --------------------------------------------------------------------------------- |
| Description | The memory capacity size in bytes of the source host that initiated the activity. |
| Datatype    | Number                                                                            |
| Dataclass   | Scalar                                                                            |
| Unit        | Bytes                                                                             |

#### `xdm.source.host.state`

|             |                                                                                                                                                                 |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The state of the source host that initiated the activity.                                                                                                       |
| Datatype    | [`XDM_CONST.HOST_STATE_TYPE`](../../consts/host-state-type)                                                                                                     |
| Dataclass   | Scalar                                                                                                                                                          |
| Examples    | XDM\_CONST.HOST\_STATE\_TYPE\_RUNNING, XDM\_CONST.HOST\_STATE\_TYPE\_SUSPENDED, XDM\_CONST.HOST\_STATE\_TYPE\_STOPPED, XDM\_CONST.HOST\_STATE\_TYPE\_TERMINATED |

#### `xdm.source.host.found_in_vm_image`

|             |                                                                              |
| ----------- | ---------------------------------------------------------------------------- |
| Description | Whether a finding present on of the source host that initiated the activity. |
| Datatype    | Boolean                                                                      |
| Dataclass   | Scalar                                                                       |
