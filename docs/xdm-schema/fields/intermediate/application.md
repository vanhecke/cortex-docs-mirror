# xdm.intermediate.application

Path: XSIAM Data Model Schema > XDM Fields > xdm.intermediate > xdm.intermediate.application
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/intermediate/application
Products: cortex-xsiam
The intermediate application that handled the activity.

|  |  |
| --- | --- |
| Datatype | Compound.Application |
| Dataclass | Compound |

## Fields

#### `xdm.intermediate.application.name`

|  |  |
| --- | --- |
| Description | The name of the intermediate application that handled the activity. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.intermediate.application.version`

|  |  |
| --- | --- |
| Description | The version of the intermediate application that handled the activity. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.intermediate.application.publisher`

|  |  |
| --- | --- |
| Description | The publisher (vendor/company) of the intermediate application that handled the activity. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.intermediate.application.installation_timestamp`

|  |  |
| --- | --- |
| Description | The installation time of the intermediate application that handled the activity. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.intermediate.application.from_appstore`

|  |  |
| --- | --- |
| Description | Whether the intermediate application that handled the activity was installed from an application store. |
| Datatype | Boolean |
| Dataclass | Scalar |

#### `xdm.intermediate.application.bundle_id`

|  |  |
| --- | --- |
| Description | The Bundle ID of the intermediate application that handled the activity. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | com.abc.def |
