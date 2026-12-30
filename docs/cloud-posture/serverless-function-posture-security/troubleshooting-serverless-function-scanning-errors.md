# Troubleshooting serverless function scanning errors

Path: Cortex Cloud Posture Management > Serverless function posture security > Troubleshooting serverless function scanning errors
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/serverless-function-posture-security/troubleshooting-serverless-function-scanning-errors
When a serverless function scan fails, the scanning error tells you which function failed, why it failed, and whether Cortex Cloud will retry the scan.

### What a scanning error includes

* **The name of the serverless function** that failed to scan.
* **The asset ID** of the function, so you can find it in the asset inventory.
* **A description of the failure.** When a function isn't supported, the error lists the supported deployment types.
* **A retry indication.** The error says whether Cortex Cloud will retry the scan automatically.

Errors that can't succeed on a retry, such as access-denied errors, aren't retried. Fix the cause, and then rescan the function.

#### Scanning error messages

Each scanning error message names the cloud service that returned the error. In the messages below, _service_ stands for one of the following:

| Cloud provider | Service |
| --- | --- |
| AWS | AWS Lambda API, Amazon S3 |
| Azure | Azure Resource Manager, Azure Blob Storage, Azure Files, Azure Function App deployment service (Kudu) |
| Google Cloud | Google Cloud Functions API, Google Cloud Run API, Google Cloud Storage |

If the service can't be identified, the message refers to it generically as "a service".

| Error type | Message |
| --- | --- |
| Unauthorized | *Service* denied access while scanning this function. Verify that the credentials used for scanning are valid and have read access to this function and its associated resources. |
| CertificateIssue | A secure connection to *service* could not be established because its certificate could not be verified. |
| Unreachable | The scanner could not connect to *service*, which is required to scan this function. |
| InvalidURL | An address required to scan this function is not a valid URL. If you configured a custom address, verify that it is correct and begins with https://. |
| RateLimited | The scan did not complete because *service* limited the number of requests from the scanner. This condition is typically temporary. |
| NotFound | *Service* reported that this function, or a resource it depends on, was not found. It may have been deleted or moved after it was discovered. |
| UnexpectedResponse | *Service* returned an unexpected response while scanning this function. |
| Timeout | The scan did not complete because it exceeded the time limit or was cancelled. |
| InternalError | This function could not be scanned due to an unexpected error. |
| FunctionNotSupported | This function cannot be scanned because its deployment type or configuration is not supported. |
| FunctionNotSupported (Azure) | This function cannot be scanned because its deployment type or configuration is not supported. Only Function Apps that run from a package in Blob Storage or from an Azure Files share are supported. |
| FunctionNotSupported (AWS) | This function cannot be scanned because its package type is Image. Only functions deployed as .zip archives are supported. |

### Missing or failed scans of private Azure Function Apps

To scan private Azure Function Apps, **Allow connection to private serverless functions** must be on for the function's cloud instance, and the updated Terraform or ARM template must be applied. If a private Function App isn't scanned, check its scan results in the asset inventory:

* **No scan results and no scanning error:** The setting is off, or it was turned on recently and the function hasn't been scanned yet. If the setting is off, turn it on and apply the updated template.
* **The scan failed with an error:** The updated template wasn't applied before the function was scanned, so Cortex Cloud couldn't create a private endpoint to the function's storage account. Apply the updated template.

In both cases, the function is scanned the next time Cortex Cloud processes its asset. To scan it now, see [Rescan after you fix an error](#rescan-after-you-fix-an-error).

If you apply the updated template before the function's next scan, no error appears. For more information, see [Onboard Microsoft Azure](../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/how-to-onboard-microsoft-azure.md).

### Rescan after you fix an error

* To rescan one function, see [Rescan a serverless function](../cloud-inventory-and-environment/asset-classes/compute-assets/serverless-functions-assets.md).
