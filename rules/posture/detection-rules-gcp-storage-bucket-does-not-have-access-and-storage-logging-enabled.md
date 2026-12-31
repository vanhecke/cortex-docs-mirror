# GCP Storage Bucket does not have Access and Storage Logging enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000075
FType: GCP Storage Bucket does not have Access and Storage Logging enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-bucket-does-not-have-access-and-storage-logging-enabled

## Description

GCP Google Cloud Storage (GCS) buckets without Access and Storage Logging enabled pose a significant security risk, hindering incident response and compliance efforts by lacking crucial audit trails. Google Cloud Storage (GCS) buckets might store sensitive data; disabling logging prevents monitoring of access attempts, data modifications, and deletions. Untrusted IP addresses accessing a bucket without logging remain undetected, potentially leading to data exfiltration or unauthorized changes. This lack of visibility hinders incident response and forensic analysis. The impact of this misconfiguration is significant, including data loss, regulatory non-compliance, and reputational damage. Comprehensive logging is essential for maintaining data integrity, identifying security threats, and complying with security and privacy regulations. It allows for thorough post-incident investigations. Remediate this risk by enabling both Access and Storage Logging for all GCS buckets. Regularly review and monitor these logs for suspicious activities. Implement a robust security information and event management (SIEM) system to analyze logs and trigger alerts on unusual behavior.

## Remediation

Follow the steps mentioned in the below link to enable Access and Storage logs using GSUTIL or JSON API. Reference : https://cloud.google.com/storage/docs/access-logs
