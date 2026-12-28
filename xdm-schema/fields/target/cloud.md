---
tags:
  - cortex-xsiam
---

# xdm.target.cloud

cloud specific information

|           |                |
| --------- | -------------- |
| Datatype  | Compound.Cloud |
| Dataclass | Compound       |

## Field groups

* [`xdm.target.cloud.function`](cloud/function)

## Fields

#### `xdm.target.cloud.provider`

|             |                                                                                                                                                                                |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | The cloud provider.                                                                                                                                                            |
| Datatype    | [`XDM_CONST.CLOUD_PROVIDER`](../../consts/cloud-provider)                                                                                                                      |
| Dataclass   | Scalar                                                                                                                                                                         |
| Examples    | XDM\_CONST.CLOUD\_PROVIDER\_AWS, XDM\_CONST.CLOUD\_PROVIDER\_GCP, XDM\_CONST.CLOUD\_PROVIDER\_AZURE, XDM\_CONST.CLOUD\_PROVIDER\_ALIBABA, XDM\_CONST.CLOUD\_PROVIDER\_ON\_PREM |

#### `xdm.target.cloud.geo_region`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | The cloud provider's cloud geo region name. |
| Datatype    | String                                      |
| Dataclass   | Scalar                                      |
| Examples    | APAC, NORTH\_AMERICA, EUROPE                |

#### `xdm.target.cloud.region`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | The cloud provider's cloud region name. |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |
| Examples    | us-east-2, eu-west-2, me-south-1        |

#### `xdm.target.cloud.zone`

|             |                                                                          |
| ----------- | ------------------------------------------------------------------------ |
| Description | The cloud zone/sub region within a certain region in the cloud provider. |
| Datatype    | String                                                                   |
| Dataclass   | Scalar                                                                   |
| Examples    | us-east-1a                                                               |

#### `xdm.target.cloud.project`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | The project name in which the log was reported. |
| Datatype    | String                                          |
| Dataclass   | Scalar                                          |

#### `xdm.target.cloud.project_hierarchy`

|             |                                                    |
| ----------- | -------------------------------------------------- |
| Description | The project's parent folders / organization unit.  |
| Datatype    | String                                             |
| Dataclass   | Array                                              |
| Examples    | \['Palo Alto Networks', 'Cortex Analytics', 'dev'] |

#### `xdm.target.cloud.project_id`

|             |                                               |
| ----------- | --------------------------------------------- |
| Description | The project id in which the log was reported. |
| Datatype    | String                                        |
| Dataclass   | Scalar                                        |

#### `xdm.target.cloud.vpc_id`

|             |                                                    |
| ----------- | -------------------------------------------------- |
| Description | The VPC ID in which the cloud resource is located. |
| Datatype    | String                                             |
| Dataclass   | Scalar                                             |

#### `xdm.target.cloud.service`

|             |                                                                                                                                                                                                                                                            |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The cloud service name to which this cloud asset belongs to                                                                                                                                                                                                |
| Datatype    | `XDM_CONST.CLOUD_SERVICE_TYPE`                                                                                                                                                                                                                             |
| Dataclass   | Scalar                                                                                                                                                                                                                                                     |
| Examples    | XDM\_CONST.CLOUD\_SERVICE\_TYPE\_AWS\_ACM\_PCA, XDM\_CONST.CLOUD\_SERVICE\_TYPE\_AWS\_ACCOUNT\_MANAGEMENT, XDM\_CONST.CLOUD\_SERVICE\_TYPE\_AWS\_AMPLIFY, XDM\_CONST.CLOUD\_SERVICE\_TYPE\_AWS\_APP\_MESH, XDM\_CONST.CLOUD\_SERVICE\_TYPE\_AWS\_APPRUNNER |

#### `xdm.target.cloud.tags`

|             |                                                     |
| ----------- | --------------------------------------------------- |
| Description | Extra identifying information related to the object |
| Datatype    | Json                                                |
| Dataclass   | Scalar                                              |
| Examples    | {'environment': 'production', 'department': 'IT'}   |
