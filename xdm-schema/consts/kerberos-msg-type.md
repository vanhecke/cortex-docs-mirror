---
tags:
  - cortex-xsiam
---

# XDM\_CONST.KERBEROS\_MSG\_TYPE

Kerberos 5 message type assigned numbers.

| Original | Mapped                                     | Description                                         |
| -------- | ------------------------------------------ | --------------------------------------------------- |
| 10       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_AS\_REQ    | Request for initial authentication.                 |
| 11       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_AS\_REP    | Response to KRB\_AS\_REQ request.                   |
| 12       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_TGS\_REQ   | Request for authentication based on TGT.            |
| 13       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_TGS\_REP   | Response to KRB\_TGS\_REQ request.                  |
| 14       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_AP\_REQ    | request to server.                                  |
| 15       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_AP\_REP    | Response to KRB\_AP\_REQ\_MUTUAL.                   |
| 16       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_RESERVED16 | Reserved for user-to-user krb\_tgt\_request.        |
| 17       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_RESERVED17 | Reserved for user-to-user krb\_tgt\_reply.          |
| 20       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_SAFE       | Safe (checksummed) application message.             |
| 21       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_PRIV       | Private (encrypted) application message.            |
| 22       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_CRED       | Private (encrypted) message to forward credentials. |
| 30       | XDM\_CONST.KERBEROS\_MSG\_TYPE\_ERROR      | Error response                                      |
