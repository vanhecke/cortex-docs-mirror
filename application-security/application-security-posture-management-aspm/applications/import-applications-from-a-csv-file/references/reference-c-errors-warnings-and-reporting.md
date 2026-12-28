---
description: Error and warning codes returned by the CSV import, and how each is reported.
tags:
  - cortex-cloud
  - appsec
---

# Reference C: Errors, warnings, and reporting

This appendix lists every error and warning code the import path returns and explains how each is reported and handled.

#### How errors are reported

Every error carries a code, a human-readable message, and a row number. The row value identifies the CSV data row, numbered from one, excluding the header. A value of `-1` marks a file-level error that is not attributable to a single row. Row-level messages begin with the application name from the row, in double quotes.

Only the first five errors are returned. The response reports at most five errors, while errorCount reports the true total. Both the console and the API are subject to the cap.

When errorCount exceeds five, correct the five reported errors, resubmit, and read the next five. A file reporting errorCount: 40 needs at least eight submissions, so validating the file against [reference-a-csv-column-contract](reference-a-csv-column-contract "mention") and [reference-b-asset-selection-values](reference-b-asset-selection-values "mention") locally is usually faster than resubmitting.

Fatal errors suppress row-level reporting. A payload that is too large, a header mismatch, or a row-count overflow halts processing immediately, and the response reports only that single file-level error. Row-level defects in the same file are not reported until the fatal condition is corrected.

Validation errors suppress warnings. A file with a validation error reports no warnings, because warnings are computed only for a file that passes validation. A QUOTA\_EXCEEDED response is the exception: quota is checked after rows are classified, so that response carries the warnings as well.

#### Error codes

Every error fails the whole file. Nothing is created or updated.

| Code                     | Scope | Raised when                                                                                                                                                                     | Resolution                                                                                                                                                           |
| ------------------------ | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PAYLOAD\_TOO\_LARGE      | File  | The CSV content exceeds 10 MB                                                                                                                                                   | Split the file into smaller batches                                                                                                                                  |
| INVALID\_CSV\_HEADERS    | File  | The header row does not match the contract exactly                                                                                                                              | Regenerate the file from the CSV template                                                                                                                            |
| TOO\_MANY\_ROWS          | File  | The file contains more data rows than the row limit. See [Reference D](https://docs.google.com/document/d/1T8UzgXhcyfeSdIkma3JIjtkiqe9pijSQ7NVdxL6uvN4/edit#reference-d-limits) | Split the file into smaller batches                                                                                                                                  |
| QUOTA\_EXCEEDED          | File  | The application quota is already reached, or creating the file's new applications would exceed the quota. Rows that update applications are not counted                         | Delete unused applications, request a quota increase, or move new applications into a later file                                                                     |
| INTERNAL\_ERROR          | File  | The platform failed while processing the file                                                                                                                                   | Retry later. Nothing was created or updated                                                                                                                          |
| REQUIRED\_FIELD\_MISSING | Row   | name is empty, or the asset selection filter is absent                                                                                                                          | Populate the required columns                                                                                                                                        |
| INVALID\_ENUM            | Row   | A value in an enum-constrained column is not a permitted value                                                                                                                  | Correct the value. See [Reference A](https://docs.google.com/document/d/1T8UzgXhcyfeSdIkma3JIjtkiqe9pijSQ7NVdxL6uvN4/edit#reference-a-csv-column-contract)           |
| INVALID\_COMBINATION     | Row   | The section, filterType, and provider values do not form a valid combination                                                                                                    | Correct the combination. See [Reference B](https://docs.google.com/document/d/1T8UzgXhcyfeSdIkma3JIjtkiqe9pijSQ7NVdxL6uvN4/edit#reference-b-asset-selection-values)  |
| INVALID\_URL             | Row   | A criteria value for a repository or organization filter is not an http or https URL                                                                                            | Supply a fully qualified URL                                                                                                                                         |
| INVALID\_CRITERIA\_VALUE | Row   | criteriaValues is empty, or an entry does not match the required paired format                                                                                                  | Correct the value format. See [Reference B](https://docs.google.com/document/d/1T8UzgXhcyfeSdIkma3JIjtkiqe9pijSQ7NVdxL6uvN4/edit#reference-b-asset-selection-values) |
| INVALID\_TAG\_FORMAT     | Row   | A tag entry is not a well-formed key:value pair                                                                                                                                 | Correct the tag. Both the key and the value must be non-empty                                                                                                        |
| TOO\_MANY\_TAGS          | Row   | The row defines more than seven tags                                                                                                                                            | Reduce the tag count to seven or fewer                                                                                                                               |

Duplicate names and duplicate asset selections are never errors — within the file or against the tenant. They are reported as warnings.

#### Warning codes

A warning never fails the file. The affected rows are skipped and every other row is processed.

| Code                         | Rows skipped                                                                                                                 |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| DUPLICATE\_ROW\_IN\_FILE     | Rows that repeat an earlier row in the file with the same name and the same asset selection                                  |
| PARTIAL\_DUPLICATE\_IN\_FILE | Rows that share only the name, or only the asset selection, with an earlier row in the file                                  |
| PARTIAL\_KEY\_CONFLICT       | Rows that match an existing application by name or by asset selection but not both, or that match two different applications |
| NO\_CHANGES                  | Rows that match an existing application whose metadata is already identical                                                  |

The response carries one entry per warning code. Each entry's rows value lists the affected rows in ascending order, with consecutive rows merged into ranges. At most 20 ranges are listed; further ranges are summarized as and N more. The warningCount field always reports the true number of skipped rows.

#### Console error messages

The console displays the platform's errors in the dialog, one at a time, under the title Upload failed: Error 1/5. When more errors exist than the five returned, the title adds the number not shown, and an information tooltip explains that only the first errors are shown and that fixing these and re-uploading reveals any remaining issues. Row-level errors are displayed as Row 12: \<message>. File-level errors — a header mismatch, a row-count overflow, a quota failure, an internal error — are displayed without a row prefix.

The console also produces these messages itself. None carries row detail, and none indicates that any part of the file was accepted.

| Condition                                                         | Message                                                                    |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------- |
| The selected file exceeds the size limit                          | File exceeds the maximum size of 10MB                                      |
| The selected file is not a CSV file                               | Unsupported file type. Only .CSV files are allowed                         |
| The selected file could not be read, or the import request failed | The file could not be processed. Please check the CSV format and try again |
| The template download failed                                      | Something went wrong while downloading the template. Please try again      |
