# Troubleshooting serverless function scanning errors

When a serverless function scan fails, the scanning error tells you which function failed, why it failed, and whether Cortex Cloud will retry the scan.

### What a scanning error includes

* **The name of the serverless function** that failed to scan.
* **The asset ID** of the function, so you can find it in the asset inventory.
* **A description of the failure.** When a function isn't supported, the error lists the supported deployment types.
* **A retry indication.** The error says whether Cortex Cloud will retry the scan automatically.

Errors that can't succeed on a retry, such as access-denied errors, aren't retried. Fix the cause, and then rescan the function.

#### Scanning error messages

Each scanning error message names the cloud service that returned the error. In the messages below, _service_ stands for one of the following:

<table><thead><tr><th width="270.3629150390625">Cloud provider</th><th>Service</th></tr></thead><tbody><tr><td>AWS</td><td>AWS Lambda API, Amazon S3</td></tr><tr><td>Azure</td><td>Azure Resource Manager, Azure Blob Storage, Azure Files, Azure Function App deployment service (Kudu)</td></tr><tr><td>Google Cloud</td><td>Google Cloud Functions API, Google Cloud Run API, Google Cloud Storage</td></tr></tbody></table>

If the service can't be identified, the message refers to it generically as "a service".

<table><thead><tr><th width="270.2933349609375">Error type</th><th>Message</th></tr></thead><tbody><tr><td>Unauthorized</td><td><em>Service</em> denied access while scanning this function. Verify that the credentials used for scanning are valid and have read access to this function and its associated resources.</td></tr><tr><td>CertificateIssue</td><td>A secure connection to <em>service</em> could not be established because its certificate could not be verified.</td></tr><tr><td>Unreachable</td><td>The scanner could not connect to <em>service</em>, which is required to scan this function.</td></tr><tr><td>InvalidURL</td><td>An address required to scan this function is not a valid URL. If you configured a custom address, verify that it is correct and begins with https://.</td></tr><tr><td>RateLimited</td><td>The scan did not complete because <em>service</em> limited the number of requests from the scanner. This condition is typically temporary.</td></tr><tr><td>NotFound</td><td><em>Service</em> reported that this function, or a resource it depends on, was not found. It may have been deleted or moved after it was discovered.</td></tr><tr><td>UnexpectedResponse</td><td><em>Service</em> returned an unexpected response while scanning this function.</td></tr><tr><td>Timeout</td><td>The scan did not complete because it exceeded the time limit or was cancelled.</td></tr><tr><td>InternalError</td><td>This function could not be scanned due to an unexpected error.</td></tr><tr><td>FunctionNotSupported</td><td>This function cannot be scanned because its deployment type or configuration is not supported.</td></tr><tr><td>FunctionNotSupported (Azure)</td><td>This function cannot be scanned because its deployment type or configuration is not supported. Only Function Apps that run from a package in Blob Storage or from an Azure Files share are supported.</td></tr><tr><td>FunctionNotSupported (AWS)</td><td>This function cannot be scanned because its package type is Image. Only functions deployed as .zip archives are supported.</td></tr></tbody></table>

### Missing or failed scans of private Azure Function Apps

To scan private Azure Function Apps, **Allow connection to private serverless functions** must be on for the function's cloud instance, and the updated Terraform or ARM template must be applied. If a private Function App isn't scanned, check its scan results in the asset inventory:

* **No scan results and no scanning error:** The setting is off, or it was turned on recently and the function hasn't been scanned yet. If the setting is off, turn it on and apply the updated template.
* **The scan failed with an error:** The updated template wasn't applied before the function was scanned, so Cortex Cloud couldn't create a private endpoint to the function's storage account. Apply the updated template.

In both cases, the function is scanned the next time Cortex Cloud processes its asset. To scan it now, see [Rescan after you fix an error](#rescan-after-you-fix-an-error).

If you apply the updated template before the function's next scan, no error appears. For more information, see [Onboard Microsoft Azure](../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/how-to-onboard-microsoft-azure).

### Rescan after you fix an error

* To rescan one function, see [Rescan a serverless function](../../cloud-inventory-and-environment/asset-classes/compute-assets/serverless-functions-assets#rescan-a-serverless-function).
