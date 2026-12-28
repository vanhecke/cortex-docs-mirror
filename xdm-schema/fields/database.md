---
tags:
  - cortex-xsiam
---

# xdm.database

A database action such as query/update/alter.

|           |                   |
| --------- | ----------------- |
| Datatype  | Compound.Database |
| Dataclass | Compound          |

## Fields

#### `xdm.database.connection_id`

|             |                                                  |
| ----------- | ------------------------------------------------ |
| Description | The ID of the connection to the database server. |
| Datatype    | String                                           |
| Dataclass   | Scalar                                           |

#### `xdm.database.connection_flags`

|             |                                                                   |
| ----------- | ----------------------------------------------------------------- |
| Description | The flags regarding the client connection to the database server. |
| Datatype    | String                                                            |
| Dataclass   | Scalar                                                            |

#### `xdm.database.operation`

|             |                                                                                                                                                                        |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The database operation name.                                                                                                                                           |
| Datatype    | [`XDM_CONST.DB_OPERATION`](../consts/db-operation)                                                                                                                     |
| Dataclass   | Scalar                                                                                                                                                                 |
| Examples    | XDM\_CONST.DB\_OPERATION\_QUERY, XDM\_CONST.DB\_OPERATION\_UPDATE, XDM\_CONST.DB\_OPERATION\_CREATE, XDM\_CONST.DB\_OPERATION\_DELETE, XDM\_CONST.DB\_OPERATION\_ALTER |

#### `xdm.database.name`

|             |                    |
| ----------- | ------------------ |
| Description | The database name. |
| Datatype    | String             |
| Dataclass   | Scalar             |

#### `xdm.database.schema`

|             |                                                  |
| ----------- | ------------------------------------------------ |
| Description | The schema context in which the action occurred. |
| Datatype    | String                                           |
| Dataclass   | Scalar                                           |

#### `xdm.database.tables`

|             |                                            |
| ----------- | ------------------------------------------ |
| Description | The names of the tables used in the query. |
| Datatype    | String                                     |
| Dataclass   | Array                                      |

#### `xdm.database.statement`

|             |                   |
| ----------- | ----------------- |
| Description | The actual query. |
| Datatype    | String            |
| Dataclass   | Scalar            |

#### `xdm.database.affected_rows`

|             |                                           |
| ----------- | ----------------------------------------- |
| Description | The number of rows affected by the query. |
| Datatype    | Number                                    |
| Dataclass   | Scalar                                    |

#### `xdm.database.response_time`

|             |                                   |
| ----------- | --------------------------------- |
| Description | The operation runtime in seconds. |
| Datatype    | Number                            |
| Dataclass   | Scalar                            |
| Unit        | Seconds                           |
