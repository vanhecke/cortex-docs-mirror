---
description: Import or reconcile application definitions from a CSV file programmatically.
tags:
  - cortex-cloud
  - appsec
---

# API workflow

Use the API workflow when you maintain application definitions outside Cortex Cloud and need to load or reconcile the definitions programmatically — an initial inventory build, a periodic synchronization job, or onboarding a newly acquired business unit .

For detailed information about the CSV import API, refer to [Applications](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/applications "mention").

#### Supported operations

| Operation             | Method | Endpoint                                           | Description                                                                                                                                     |
| --------------------- | ------ | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Download CSV template | GET    | /public\_api/appsec/v1/application/csv-template    | Returns the canonical CSV template as a string, including the header row and example rows.                                                      |
| Import applications   | POST   | /public\_api/appsec/v1/application/import          | Validates a CSV payload, classifies each row as a create, an update, or a skip, and queues the creates and updates for asynchronous processing. |
| List applications     | GET    | /public\_api/appsec/v1/application                 | Returns the current application inventory, paginated. Used to verify what an import created.                                                    |
| Get an application    | GET    | /public\_api/appsec/v1/application/{applicationId} | Returns a single application with its business metadata. Used to confirm an import update.                                                      |
| Update an application | PUT    | /public\_api/appsec/v1/application/{applicationId} | Modifies an application that already exists, addressed by application identifier.                                                               |
| Delete an application | DELETE | /public\_api/appsec/v1/application/{applicationId} | Permanently deletes a single application. Used to remove applications that left the system of record.                                           |

### Data references and limits

To ensure your file passes validation, you must adhere strictly to the platform's data contracts:

* **Column rules** ([Reference A](references/reference-a-csv-column-contract)): The file must contain exactly 20 columns in the correct order. Multi-value columns (like multiple owners) and custom tags must be separated by the pipe character (|)
* **Asset selection format** ([Reference B](references/reference-b-asset-selection-values)): You must provide a valid combination of section (code or run), filterType, and provider. Some criteria values require specific delimiters, such as double colons for Kubernetes (cluster::namespace) or a special three-character sequence for resource tags (key\~!\~value)
* **Error caps** ([Reference C](references/reference-c-errors-warnings-and-reporting)): The validation response will only list a maximum of 5 errors at a time. If your file has more, you must correct the first five and resubmit to reveal the rest
* **System Limits** ([Reference D](references/reference-d-limits)): The file cannot exceed 10 MB or your tenant application quota (capped at 5,000 rows per file). Each application accepts up to 7 pipe-separated key:value tags in the tags column (for example, env:prod|cost-center:CC-1000)
