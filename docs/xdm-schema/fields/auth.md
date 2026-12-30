# xdm.auth

Path: XSIAM Data Model Schema > XDM Fields > xdm.auth
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/auth
Products: cortex-xsiam
The Auth section is used for both authentication and authorization attempts, such as Kerberos, NTLM, Oauth2, Login, MFA, or SSO.In case of authentication/authorization over the network or from endpoint data, it is preferred to use the Auth section.

## Field groups

* [`xdm.auth.kerberos_tgt`](auth/kerberos-tgt.md)
* [`xdm.auth.kerberos_tgs`](auth/kerberos-tgs.md)
* [`xdm.auth.ntlm`](auth/ntlm.md)
* [`xdm.auth.mfa`](auth/mfa.md)

## Fields

#### `xdm.auth.service`

|  |  |
| --- | --- |
| Description | The authentication service name. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.auth.auth_method`

|  |  |
| --- | --- |
| Description | Detected authentication method. Results could be none, form based authentication (e.g. user ID and password), or a single-sign on method. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | No Auth Detected, Form Based Auth, Okta, Linkedin Sign-in |

#### `xdm.auth.privilege_level`

|  |  |
| --- | --- |
| Description | The privilege level. |
| Datatype | [`XDM_CONST.PRIVILEGE_LEVEL`](../consts/privilege-level.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.PRIVILEGE_LEVEL_GUEST, XDM_CONST.PRIVILEGE_LEVEL_USER, XDM_CONST.PRIVILEGE_LEVEL_ADMIN, XDM_CONST.PRIVILEGE_LEVEL_SYSTEM |

#### `xdm.auth.is_mfa_needed`

|  |  |
| --- | --- |
| Description | Whether multi-factor authentication was needed in this authentication attempt. |
| Datatype | Boolean |
| Dataclass | Scalar |
