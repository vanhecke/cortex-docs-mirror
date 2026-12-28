---
tags:
  - cortex-xsiam
---

# xdm.auth

The Auth section is used for both authentication and authorization attempts, such as Kerberos, NTLM, Oauth2, Login, MFA, or SSO.In case of authentication/authorization over the network or from endpoint data, it is preferred to use the Auth section.

## Field groups

* [`xdm.auth.kerberos_tgt`](auth/kerberos-tgt)
* [`xdm.auth.kerberos_tgs`](auth/kerberos-tgs)
* [`xdm.auth.ntlm`](auth/ntlm)
* [`xdm.auth.mfa`](auth/mfa)

## Fields

#### `xdm.auth.service`

|             |                                  |
| ----------- | -------------------------------- |
| Description | The authentication service name. |
| Datatype    | String                           |
| Dataclass   | Scalar                           |

#### `xdm.auth.auth_method`

|             |                                                                                                                                           |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Description | Detected authentication method. Results could be none, form based authentication (e.g. user ID and password), or a single-sign on method. |
| Datatype    | String                                                                                                                                    |
| Dataclass   | Scalar                                                                                                                                    |
| Examples    | No Auth Detected, Form Based Auth, Okta, Linkedin Sign-in                                                                                 |

#### `xdm.auth.privilege_level`

|             |                                                                                                                                                |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The privilege level.                                                                                                                           |
| Datatype    | [`XDM_CONST.PRIVILEGE_LEVEL`](../consts/privilege-level)                                                                                       |
| Dataclass   | Scalar                                                                                                                                         |
| Examples    | XDM\_CONST.PRIVILEGE\_LEVEL\_GUEST, XDM\_CONST.PRIVILEGE\_LEVEL\_USER, XDM\_CONST.PRIVILEGE\_LEVEL\_ADMIN, XDM\_CONST.PRIVILEGE\_LEVEL\_SYSTEM |

#### `xdm.auth.is_mfa_needed`

|             |                                                                                |
| ----------- | ------------------------------------------------------------------------------ |
| Description | Whether multi-factor authentication was needed in this authentication attempt. |
| Datatype    | Boolean                                                                        |
| Dataclass   | Scalar                                                                         |
