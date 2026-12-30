# Azure SAS URL detected in code

ID: appsec/appsec_secret_382
Severity: High
Tags: cortex-cloud, appsec

A Shared Access Signature (SAS) URL that provides delegated access to resources in an Azure storage account, with specific permissions and an expiration date. Leaked SAS URLs can grant unauthorized access to read, write, or delete data in Azure storage containers and blobs, posing a direct risk to data confidentiality, integrity, and availability.

## Response

Revoke the Azure SAS URL immediately. Review all access logs for unauthorized activity. Generate a new credential and implement proper secret management and rotation policies.
