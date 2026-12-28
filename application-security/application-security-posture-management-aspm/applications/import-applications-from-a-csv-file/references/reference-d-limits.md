---
description: Limits enforced on CSV application imports.
tags:
  - cortex-cloud
  - appsec
---

# Reference D: Limits

This appendix lists every limit the import path enforces, including the two the console applies in the browser before a request is sent.

#### Platform limits

| Limit                                   | Value                                     | Enforcement                                                                                                |
| --------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Maximum payload size                    | 10 MB                                     | PAYLOAD\_TOO\_LARGE, file-level, fatal                                                                     |
| Maximum data rows per file              | The tenant application quota, up to 5,000 | TOO\_MANY\_ROWS, file-level, fatal                                                                         |
| Maximum errors reported                 | 5                                         | Silent truncation of the errors array; errorCount reports the true total                                   |
| Maximum row ranges reported per warning | 20                                        | Further ranges summarized as and N more; warningCount reports the true total                               |
| Maximum tags per application            | 7                                         | TOO\_MANY\_TAGS, row-level                                                                                 |
| Application quota                       | Tenant-configured, 5,000 by default       | Applies to rows that create applications. QUOTA\_EXCEEDED during Phase 1; silent truncation during Phase 2 |

The row limit counts every data row, including rows that update applications and rows that are skipped. The limit equals the tenant's application quota, capped at 5,000: a tenant whose quota has been raised above the default is still bound by 5,000 rows per file, and imports more rows by submitting multiple files. A tenant with a quota below 5,000 is bound by that lower figure.

The tag limit applies to the resulting tag set on the application, not to the number of tags added by a single operation.

#### Tenant limits

The upload dialog applies two constraints in the browser, before any request reaches the platform.

| Constraint         | Value | Behavior                                                                                           |
| ------------------ | ----- | -------------------------------------------------------------------------------------------------- |
| Accepted file type | .csv  | The file picker filters to CSV files. Another file type is marked in error and cannot be submitted |
| Maximum file size  | 10 MB | A larger file is marked in error in the dialog and cannot be submitted                             |

Both constraints mirror the platform limits. A file the dialog rejects never reaches the platform, so an oversized file surfaces in the console as a rejected file entry rather than as the PAYLOAD\_TOO\_LARGE error code the API returns. A file the dialog accepts is not thereby guaranteed to pass server-side validation.

**Note**: The dialog accepts one file at a time. To replace a file, select the Remove control on the file entry first, then add the new file.

<br>
