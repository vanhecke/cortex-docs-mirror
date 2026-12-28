---
tags:
  - cortex-xsiam
---

# XDM\_CONST.HTTP\_RSP\_CODE

The HTTP response code.

| Original | Mapped                                                          | Description                                 |
| -------- | --------------------------------------------------------------- | ------------------------------------------- |
| 100      | XDM\_CONST.HTTP\_RSP\_CODE\_CONTINUE                            | RFC-ietf-httpbis-semantics, Section 15.2.1  |
| 101      | XDM\_CONST.HTTP\_RSP\_CODE\_SWITCHING\_PROTOCOLS                | RFC-ietf-httpbis-semantics, Section 15.2.2  |
| 102      | XDM\_CONST.HTTP\_RSP\_CODE\_PROCESSING                          | RFC2518                                     |
| 103      | XDM\_CONST.HTTP\_RSP\_CODE\_EARLY\_HINTS                        | RFC8297                                     |
| 200      | XDM\_CONST.HTTP\_RSP\_CODE\_OK                                  | RFC-ietf-httpbis-semantics, Section 15.3.1  |
| 201      | XDM\_CONST.HTTP\_RSP\_CODE\_CREATED                             | RFC-ietf-httpbis-semantics, Section 15.3.2  |
| 202      | XDM\_CONST.HTTP\_RSP\_CODE\_ACCEPTED                            | RFC-ietf-httpbis-semantics, Section 15.3.3  |
| 203      | XDM\_CONST.HTTP\_RSP\_CODE\_NON\_\_AUTHORITATIVE\_INFORMATION   | RFC-ietf-httpbis-semantics, Section 15.3.4  |
| 204      | XDM\_CONST.HTTP\_RSP\_CODE\_NO\_CONTENT                         | RFC-ietf-httpbis-semantics, Section 15.3.5  |
| 205      | XDM\_CONST.HTTP\_RSP\_CODE\_RESET\_CONTENT                      | RFC-ietf-httpbis-semantics, Section 15.3.6  |
| 206      | XDM\_CONST.HTTP\_RSP\_CODE\_PARTIAL\_CONTENT                    | RFC-ietf-httpbis-semantics, Section 15.3.7  |
| 207      | XDM\_CONST.HTTP\_RSP\_CODE\_MULTI\_\_STATUS                     | RFC4918                                     |
| 208      | XDM\_CONST.HTTP\_RSP\_CODE\_ALREADY\_REPORTED                   | RFC5842                                     |
| 226      | XDM\_CONST.HTTP\_RSP\_CODE\_IM\_USED                            | RFC3229                                     |
| 300      | XDM\_CONST.HTTP\_RSP\_CODE\_MULTIPLE\_CHOICES                   | RFC-ietf-httpbis-semantics, Section 15.4.1  |
| 301      | XDM\_CONST.HTTP\_RSP\_CODE\_MOVED\_PERMANENTLY                  | RFC-ietf-httpbis-semantics, Section 15.4.2  |
| 302      | XDM\_CONST.HTTP\_RSP\_CODE\_FOUND                               | RFC-ietf-httpbis-semantics, Section 15.4.3  |
| 303      | XDM\_CONST.HTTP\_RSP\_CODE\_SEE\_OTHER                          | RFC-ietf-httpbis-semantics, Section 15.4.4  |
| 304      | XDM\_CONST.HTTP\_RSP\_CODE\_NOT\_MODIFIED                       | RFC-ietf-httpbis-semantics, Section 15.4.5  |
| 305      | XDM\_CONST.HTTP\_RSP\_CODE\_USE\_PROXY                          | RFC-ietf-httpbis-semantics, Section 15.4.6  |
| 307      | XDM\_CONST.HTTP\_RSP\_CODE\_TEMPORARY\_REDIRECT                 | RFC-ietf-httpbis-semantics, Section 15.4.8  |
| 308      | XDM\_CONST.HTTP\_RSP\_CODE\_PERMANENT\_REDIRECT                 | RFC-ietf-httpbis-semantics, Section 15.4.9  |
| 400      | XDM\_CONST.HTTP\_RSP\_CODE\_BAD\_REQUEST                        | RFC-ietf-httpbis-semantics, Section 15.5.1  |
| 401      | XDM\_CONST.HTTP\_RSP\_CODE\_UNAUTHORIZED                        | RFC-ietf-httpbis-semantics, Section 15.5.2  |
| 402      | XDM\_CONST.HTTP\_RSP\_CODE\_PAYMENT\_REQUIRED                   | RFC-ietf-httpbis-semantics, Section 15.5.3  |
| 403      | XDM\_CONST.HTTP\_RSP\_CODE\_FORBIDDEN                           | RFC-ietf-httpbis-semantics, Section 15.5.4  |
| 404      | XDM\_CONST.HTTP\_RSP\_CODE\_NOT\_FOUND                          | RFC-ietf-httpbis-semantics, Section 15.5.5  |
| 405      | XDM\_CONST.HTTP\_RSP\_CODE\_METHOD\_NOT\_ALLOWED                | RFC-ietf-httpbis-semantics, Section 15.5.6  |
| 406      | XDM\_CONST.HTTP\_RSP\_CODE\_NOT\_ACCEPTABLE                     | RFC-ietf-httpbis-semantics, Section 15.5.7  |
| 407      | XDM\_CONST.HTTP\_RSP\_CODE\_PROXY\_AUTHENTICATION\_REQUIRED     | RFC-ietf-httpbis-semantics, Section 15.5.8  |
| 408      | XDM\_CONST.HTTP\_RSP\_CODE\_REQUEST\_TIMEOUT                    | RFC-ietf-httpbis-semantics, Section 15.5.9  |
| 409      | XDM\_CONST.HTTP\_RSP\_CODE\_CONFLICT                            | RFC-ietf-httpbis-semantics, Section 15.5.10 |
| 410      | XDM\_CONST.HTTP\_RSP\_CODE\_GONE                                | RFC-ietf-httpbis-semantics, Section 15.5.11 |
| 411      | XDM\_CONST.HTTP\_RSP\_CODE\_LENGTH\_REQUIRED                    | RFC-ietf-httpbis-semantics, Section 15.5.12 |
| 412      | XDM\_CONST.HTTP\_RSP\_CODE\_PRECONDITION\_FAILED                | RFC-ietf-httpbis-semantics, Section 15.5.13 |
| 413      | XDM\_CONST.HTTP\_RSP\_CODE\_CONTENT\_TOO\_LARGE                 | RFC-ietf-httpbis-semantics, Section 15.5.14 |
| 414      | XDM\_CONST.HTTP\_RSP\_CODE\_URI\_TOO\_LONG                      | RFC-ietf-httpbis-semantics, Section 15.5.15 |
| 415      | XDM\_CONST.HTTP\_RSP\_CODE\_UNSUPPORTED\_MEDIA\_TYPE            | RFC-ietf-httpbis-semantics, Section 15.5.16 |
| 416      | XDM\_CONST.HTTP\_RSP\_CODE\_RANGE\_NOT\_SATISFIABLE             | RFC-ietf-httpbis-semantics, Section 15.5.17 |
| 417      | XDM\_CONST.HTTP\_RSP\_CODE\_EXPECTATION\_FAILED                 | RFC-ietf-httpbis-semantics, Section 15.5.18 |
| 421      | XDM\_CONST.HTTP\_RSP\_CODE\_MISDIRECTED\_REQUEST                | RFC-ietf-httpbis-semantics, Section 15.5.20 |
| 422      | XDM\_CONST.HTTP\_RSP\_CODE\_UNPROCESSABLE\_CONTENT              | RFC-ietf-httpbis-semantics, Section 15.5.21 |
| 423      | XDM\_CONST.HTTP\_RSP\_CODE\_LOCKED                              | RFC4918                                     |
| 424      | XDM\_CONST.HTTP\_RSP\_CODE\_FAILED\_DEPENDENCY                  | RFC4918                                     |
| 425      | XDM\_CONST.HTTP\_RSP\_CODE\_TOO\_EARLY                          | RFC8470                                     |
| 426      | XDM\_CONST.HTTP\_RSP\_CODE\_UPGRADE\_REQUIRED                   | RFC-ietf-httpbis-semantics, Section 15.5.22 |
| 428      | XDM\_CONST.HTTP\_RSP\_CODE\_PRECONDITION\_REQUIRED              | RFC6585                                     |
| 429      | XDM\_CONST.HTTP\_RSP\_CODE\_TOO\_MANY\_REQUESTS                 | RFC6585                                     |
| 431      | XDM\_CONST.HTTP\_RSP\_CODE\_REQUEST\_HEADER\_FIELDS\_TOO\_LARGE | RFC6585                                     |
| 451      | XDM\_CONST.HTTP\_RSP\_CODE\_UNAVAILABLE\_FOR\_LEGAL\_REASONS    | RFC7725                                     |
| 500      | XDM\_CONST.HTTP\_RSP\_CODE\_INTERNAL\_SERVER\_ERROR             | RFC-ietf-httpbis-semantics, Section 15.6.1  |
| 501      | XDM\_CONST.HTTP\_RSP\_CODE\_NOT\_IMPLEMENTED                    | RFC-ietf-httpbis-semantics, Section 15.6.2  |
| 502      | XDM\_CONST.HTTP\_RSP\_CODE\_BAD\_GATEWAY                        | RFC-ietf-httpbis-semantics, Section 15.6.3  |
| 503      | XDM\_CONST.HTTP\_RSP\_CODE\_SERVICE\_UNAVAILABLE                | RFC-ietf-httpbis-semantics, Section 15.6.4  |
| 504      | XDM\_CONST.HTTP\_RSP\_CODE\_GATEWAY\_TIMEOUT                    | RFC-ietf-httpbis-semantics, Section 15.6.5  |
| 505      | XDM\_CONST.HTTP\_RSP\_CODE\_HTTP\_VERSION\_NOT\_SUPPORTED       | RFC-ietf-httpbis-semantics, Section 15.6.6  |
| 506      | XDM\_CONST.HTTP\_RSP\_CODE\_VARIANT\_ALSO\_NEGOTIATES           | RFC2295                                     |
| 507      | XDM\_CONST.HTTP\_RSP\_CODE\_INSUFFICIENT\_STORAGE               | RFC4918                                     |
| 508      | XDM\_CONST.HTTP\_RSP\_CODE\_LOOP\_DETECTED                      | RFC5842                                     |
| 511      | XDM\_CONST.HTTP\_RSP\_CODE\_NETWORK\_AUTHENTICATION\_REQUIRED   | RFC6585                                     |
