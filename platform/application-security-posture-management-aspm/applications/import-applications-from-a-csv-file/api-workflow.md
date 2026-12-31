# API workflow
> Import or reconcile application definitions from a CSV file programmatically.
Applies to: APPSEC
Other versions: APPSEC `../../../code-security/code-security-scanners/malicious-packages/api-workflow.md`; APPSEC `../../../software-supply-chain-security/risk-and-remediation/malicious-packages/api-workflow.md`; APPSEC `../../../software-supply-chain-security/visibililty-and-inventory/package-explorer/api-workflow.md`; APPSEC `../../unified-application-security-policies/api-workflow.md`
src: application-security/application-security-posture-management-aspm/applications/import-applications-from-a-csv-file/api-workflow

Use the API workflow when you maintain application definitions outside Cortex Cloud and need to load or reconcile the definitions programmatically — an initial inventory build, a periodic synchronization job, or onboarding a newly acquired business unit .

For detailed information about the CSV import API, refer to [Applications](../../../../api/aspm-cicd-and-application-security/applications~cloud.md).

#### Supported operations

| Operation | Method | Endpoint | Description |
|---|---|---|---|
| Download CSV template | GET | /public\_api/appsec/v1/application/csv-template | Returns the canonical CSV template as a string, including the header row and example rows. |
| Import applications | POST | /public\_api/appsec/v1/application/import | Validates a CSV payload, classifies each row as a create, an update, or a skip, and queues the creates and updates for asynchronous processing. |
| List applications | GET | /public\_api/appsec/v1/application | Returns the current application inventory, paginated. Used to verify what an import created. |
| Get an application | GET | /public\_api/appsec/v1/application/{applicationId} | Returns a single application with its business metadata. Used to confirm an import update. |
| Update an application | PUT | /public\_api/appsec/v1/application/{applicationId} | Modifies an application that already exists, addressed by application identifier. |
| Delete an application | DELETE | /public\_api/appsec/v1/application/{applicationId} | Permanently deletes a single application. Used to remove applications that left the system of record. |

### Data references and limits

To ensure your file passes validation, you must adhere strictly to the platform's data contracts:

* **Column rules** ([Reference A](references/reference-a-csv-column-contract.md)): The file must contain exactly 20 columns in the correct order. Multi-value columns (like multiple owners) and custom tags must be separated by the pipe character (|)
* **Asset selection format** ([Reference B](references/reference-b-asset-selection-values.md)): You must provide a valid combination of section (code or run), filterType, and provider. Some criteria values require specific delimiters, such as double colons for Kubernetes (cluster::namespace) or a special three-character sequence for resource tags (key\~!\~value)
* **Error caps** ([Reference C](references/reference-c-errors-warnings-and-reporting.md)): The validation response will only list a maximum of 5 errors at a time. If your file has more, you must correct the first five and resubmit to reveal the rest
* **System Limits** ([Reference D](references/reference-d-limits.md)): The file cannot exceed 10 MB or your tenant application quota (capped at 5,000 rows per file). Each application accepts up to 7 pipe-separated key:value tags in the tags column (for example, env:prod|cost-center:CC-1000)
