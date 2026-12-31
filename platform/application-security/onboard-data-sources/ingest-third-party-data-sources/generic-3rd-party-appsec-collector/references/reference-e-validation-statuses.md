# Reference E: Validation statuses
> Interpret SARIF validation results before uploading findings.
Applies to: APPSEC
src: application-security/application-security/onboard-data-sources/ingest-third-party-data-sources/generic-3rd-party-appsec-collector/references/reference-e-validation-statuses

| **Status** | **Description** |
|---|---|
| `VALID` | The file conforms to the expected schema and includes all required fields. It is ready for production upload. |
| `PARTIALLY_VALID` | The file is structurally valid but has warnings, such as missing optional fields. It can be uploaded with reduced finding detail. |
| `INVALID` | The file does not conform to the expected schema. Resolve validation errors before uploading. |
