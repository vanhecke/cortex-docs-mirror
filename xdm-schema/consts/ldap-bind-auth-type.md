---
tags:
  - cortex-xsiam
---

# XDM\_CONST.LDAP\_BIND\_AUTH\_TYPE

The authentication type used for the bind operation.

| Original | Mapped                                    | Description                                                                                        |
| -------- | ----------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 0        | XDM\_CONST.LDAP\_BIND\_AUTH\_TYPE\_SIMPLE | Uses a simple authentication method, where the client sends the LDAP server a clear-text password. |
| 3        | XDM\_CONST.LDAP\_BIND\_AUTH\_TYPE\_SASL   | Uses the Simple Authentication and Security Layer (SASL) to authenticate the client.               |
