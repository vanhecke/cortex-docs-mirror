# Sensitive Public Object in Private Storage
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: AZURE_STORAGE_ACCOUNT; GOOGLE_CLOUD_STORAGE_BUCKET; S3_BUCKET
Clouds: AWS; AZURE; GCP
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-public-object-in-private-storage

## Description

This rule detects sensitive data objects in private storage that are publicly accessible. Some cloud storage assets allow for object-level access control, that can enable public access to sensitive information and increases data risk. Public and unauthenticated access reduction is recommended for all assets containing sensitive information.

## Remediation

Manual steps: Azure Storage Account - Disable Public Access to Blobs in the Storage Account: Navigate to the Azure portal and open the Storage Account. Select the storage account {entity}. In the Storage Account menu, under Data storage, click on Containers. Select Change access level and choose Private (no anonymous access). Click Ok. Azure Storage Account - Remove Stored Sensitive Data: Navigate to the Azure portal and open the Storage Account. Select the storage account {entity}. In the Storage Account menu, under Data Storage, click on Containers. Browse through the containers and identify any blobs containing sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Download the blob, remove or redact the sensitive data, and then re-upload the modified blob, overwriting the original. Alternatively, delete the blob containing sensitive data if it is no longer needed. S3 Bucket - Revoke Public Access to the Object: Navigate to the Amazon S3 console. Select the bucket {entity}. Navigate to the sensitive public file. Use the Evidence section of this issue in Cortex to get insights on the sensitive objects. Under Permissions tab, identify the Access control list (ACL) section and click Edit. Make sure that the Authenticated users group (anyone with an AWS account) and Everyone (public access) groups don't have Read access to the file. Proceed with Save changes. S3 Bucket - Remove Sensitive Data from the S3 Bucket: Navigate to the Amazon S3 console. Select the bucket {entity}. Review the objects stored in the bucket and identify any sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete or redact the sensitive data from the objects. Google Cloud Storage Bucket - Revoke public access to the object: Navigate to the GCP Cloud Storage console. Select the bucket {entity}. Identify the sensitive files with the public access. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Click on the three dots icon next to each file, and choose Edit access. Remove the entries that grant public access. These entries have the value Public under Entity1. Google Cloud Storage Bucket - Remove Sensitive Data from the Bucket: Navigate to the Google Cloud Storage console. Select the bucket {entity}. Review the objects stored in the bucket and identify any sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete or redact the sensitive data from the objects.
