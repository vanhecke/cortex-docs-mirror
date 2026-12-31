# GCP storage bucket is logging to itself
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000573
FType: GCP storage bucket is logging to itself
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-bucket-is-logging-to-itself

## Description

Storage buckets logging to themselves create a recursive log loop, consuming storage resources and potentially hindering log analysis. This resource exhaustion issue can negatively impact operational efficiency. The Google Cloud Storage (GCS) service allows configuring log destinations. By default, access logs are sent to a designated location. However, directing logs back to the same storage bucket creates an infinite loop, rapidly filling the bucket and preventing legitimate log access. Attackers could exploit this to overwhelm the bucket, causing a denial-of-service condition or masking malicious activity. This misconfiguration leads to storage exhaustion, impacting operational costs and hindering security monitoring. Successful log analysis is crucial for incident response and security investigations; a compromised logging system impedes this process. Following best practices ensures efficient resource utilization and effective threat detection. To mitigate this, create a separate, dedicated GCS bucket for storing storage bucket access logs. Ensure this new bucket has appropriate permissions for log ingestion. Regularly monitor the size and activity of both the storage buckets and the log buckets to detect unusual behavior. Implement appropriate logging monitoring and alerting.

## Remediation

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: To resolve the alert, a new bucket should be created or an existing bucket other than the alerting bucket itself should be set for logging by following steps in the below-mentioned link. https://cloud.google.com/storage/docs/access-logs#delivery
