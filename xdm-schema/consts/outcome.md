---
tags:
  - cortex-xsiam
---

# XDM\_CONST.OUTCOME

A result of an activity.

| Original | Mapped                      | Description                                                                                                                                                                   |
| -------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SUCCESS  | XDM\_CONST.OUTCOME\_SUCCESS | The activity completed successfully. For example, a file was successfully transferred from one location to another.                                                           |
| FAILED   | XDM\_CONST.OUTCOME\_FAILED  | The activity did not complete successfully. For example, an attempt to delete a file failed because it was being used by another process.                                     |
| PARTIAL  | XDM\_CONST.OUTCOME\_PARTIAL | The activity completed partially successfully. For example, a batch of records were imported into a database, but some of the records were invalid and could not be imported. |
| UNKNOWN  | XDM\_CONST.OUTCOME\_UNKNOWN | The outcome of the activity is unknown, or the outcome has not been determined yet.                                                                                           |
