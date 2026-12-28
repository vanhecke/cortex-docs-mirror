---
tags:
  - cortex-xsiam
---

# xdm.source.identity.idp

The identity who initiated the activity.

|           |              |
| --------- | ------------ |
| Datatype  | Compound.Idp |
| Dataclass | Compound     |

## Fields

#### `xdm.source.identity.idp.provider`

|             |                                                                                                                                                    |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The identity provider                                                                                                                              |
| Datatype    | [`XDM_CONST.IDENTITY_PROVIDER`](../../../consts/identity-provider)                                                                                 |
| Dataclass   | Scalar                                                                                                                                             |
| Examples    | XDM\_CONST.IDENTITY\_PROVIDER\_OKTA, XDM\_CONST.IDENTITY\_PROVIDER\_AWS\_IDENTITY\_CENTER, XDM\_CONST.IDENTITY\_PROVIDER\_AZURE\_ACTIVE\_DIRECTORY |
