---
description: Interpret SARIF validation results before uploading findings.
tags:
  - cortex-cloud
  - appsec
---

# Reference E: Validation statuses

| **Status**        | **Description**                                                                                                                   |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `VALID`           | The file conforms to the expected schema and includes all required fields. It is ready for production upload.                     |
| `PARTIALLY_VALID` | The file is structurally valid but has warnings, such as missing optional fields. It can be uploaded with reduced finding detail. |
| `INVALID`         | The file does not conform to the expected schema. Resolve validation errors before uploading.                                     |
