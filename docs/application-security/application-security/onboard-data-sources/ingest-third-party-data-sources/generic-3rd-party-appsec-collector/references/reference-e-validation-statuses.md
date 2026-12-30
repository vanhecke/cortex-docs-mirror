# Reference E: Validation statuses

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Ingest third-party data sources > Generic 3rd Party AppSec Collector > References > Reference E: Validation statuses
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/ingest-third-party-data-sources/generic-3rd-party-appsec-collector/references/reference-e-validation-statuses
Products: cortex-cloud, appsec
Summary: Interpret SARIF validation results before uploading findings.
| **Status** | **Description** |
| --- | --- |
| `VALID` | The file conforms to the expected schema and includes all required fields. It is ready for production upload. |
| `PARTIALLY_VALID` | The file is structurally valid but has warnings, such as missing optional fields. It can be uploaded with reduced finding detail. |
| `INVALID` | The file does not conform to the expected schema. Resolve validation errors before uploading. |
