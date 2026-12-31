# GCP Bucket containing Operations Suite Logs have bucket logging disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000100
FType: GCP Bucket containing Operations Suite Logs have bucket logging disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-bucket-containing-operations-suite-logs-have-bucket-logging-disabled

## Description

Cloud Storage buckets containing Operations Suite logs with logging disabled pose a significant security risk. Disabling logging prevents the detection of unauthorized access or data exfiltration attempts targeting sensitive operational data. Google Cloud Storage (GCS) buckets store Operations Suite logs, crucial for security monitoring and incident response. Without bucket logging enabled, malicious actors could potentially access or modify these logs undetected, hindering incident investigation and compromise detection. This lack of visibility creates a blind spot, making it difficult to identify and respond to security incidents effectively. The impact of this misconfiguration is a significant reduction in the organization's ability to detect and respond to security incidents. Lack of logging on these critical buckets hampers forensic analysis and reduces the effectiveness of security monitoring. Enabling logging provides a complete audit trail of all bucket activity, allowing for faster incident response and improved security posture. To mitigate this risk, immediately enable bucket logging on all GCS buckets storing Operations Suite logs. Regularly review and monitor the logs for suspicious activity. Implement robust access control policies, restricting access to only authorized users and services. Consider centralized log management to improve visibility and analysis capabilities.

## Remediation

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: Follow the below mentioned URL to enable logging for a bucket: https://cloud.google.com/storage/docs/access-logs
