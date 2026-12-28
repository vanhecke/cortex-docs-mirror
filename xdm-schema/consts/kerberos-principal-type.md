---
tags:
  - cortex-xsiam
---

# XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE

The type of the principal.

| Original | Mapped                                                | Description                                               |
| -------- | ----------------------------------------------------- | --------------------------------------------------------- |
| 0        | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_UNKNOWN         | Name type not known.                                      |
| 1        | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_PRINCIPAL       | The name of the principal, as in DCE, or for users.       |
| 2        | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_SRV\_INST       | Service and other unique instance (krbtgt).               |
| 3        | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_SRV\_HST        | Service with host name as instance (telnet, rcommands).   |
| 4        | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_SRV\_XHST       | Service with host as remaining components.                |
| 5        | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_UID             | Unique ID                                                 |
| 6        | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_X500\_PRINCIPAL | Encoded X.509 Distinguished name \[RFC2253].              |
| 7        | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_SMTP\_NAME      | Name in form of SMTP email name (e.g., user@example.com). |
| 10       | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_ENTERPRISE      | Enterprise name; may be mapped to principal name.         |
