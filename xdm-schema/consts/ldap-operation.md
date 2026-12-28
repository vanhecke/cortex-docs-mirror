---
tags:
  - cortex-xsiam
---

# XDM\_CONST.LDAP\_OPERATION

The LDAP operation type.

| Original | Mapped                                                | Description                                                          |
| -------- | ----------------------------------------------------- | -------------------------------------------------------------------- |
| 0        | XDM\_CONST.LDAP\_OPERATION\_BIND\_REQUEST             | A request to bind to the LDAP server.                                |
| 1        | XDM\_CONST.LDAP\_OPERATION\_BIND\_RESPONSE            | A response to a bind request.                                        |
| 2        | XDM\_CONST.LDAP\_OPERATION\_UNBIND\_REQUEST           | A request to unbind from the LDAP server.                            |
| 3        | XDM\_CONST.LDAP\_OPERATION\_SEARCH\_REQUEST           | A request to search the LDAP directory.                              |
| 4        | XDM\_CONST.LDAP\_OPERATION\_SEARCH\_RESULT\_ENTRY     | A search result entry returned in response to a search request.      |
| 5        | XDM\_CONST.LDAP\_OPERATION\_SEARCH\_RESULT\_DONE      | The final result in a search request.                                |
| 6        | XDM\_CONST.LDAP\_OPERATION\_MODIFY\_REQUEST           | A request to modify an LDAP entry.                                   |
| 7        | XDM\_CONST.LDAP\_OPERATION\_MODIFY\_RESPONSE          | A response to a modify request.                                      |
| 8        | XDM\_CONST.LDAP\_OPERATION\_ADD\_REQUEST              | A request to add an LDAP entry.                                      |
| 9        | XDM\_CONST.LDAP\_OPERATION\_ADD\_RESPONSE             | A response to an add request.                                        |
| 10       | XDM\_CONST.LDAP\_OPERATION\_DEL\_REQUEST              | A request to delete an LDAP entry.                                   |
| 11       | XDM\_CONST.LDAP\_OPERATION\_DEL\_RESPONSE             | A response to a delete request.                                      |
| 12       | XDM\_CONST.LDAP\_OPERATION\_MODIFY\_DN\_REQUEST       | A request to modify the distinguished name of an LDAP entry.         |
| 13       | XDM\_CONST.LDAP\_OPERATION\_MODIFY\_DN\_RESPONSE      | A response to a modify distinguished name request.                   |
| 14       | XDM\_CONST.LDAP\_OPERATION\_COMPARE\_REQUEST          | A request to compare an LDAP attribute value with an expected value. |
| 15       | XDM\_CONST.LDAP\_OPERATION\_COMPARE\_RESPONSE         | A response to a compare request.                                     |
| 16       | XDM\_CONST.LDAP\_OPERATION\_ABANDON\_REQUEST          | A request to abandon an LDAP operation.                              |
| 19       | XDM\_CONST.LDAP\_OPERATION\_SEARCH\_RESULT\_REFERENCE | A search result reference returned in response to a search request.  |
| 23       | XDM\_CONST.LDAP\_OPERATION\_EXTENDED\_REQUEST         | A request to perform an LDAP extended operation.                     |
| 24       | XDM\_CONST.LDAP\_OPERATION\_EXTENDED\_RESPONSE        | A response to an extended request.                                   |
