# Alibaba Cloud OSS bucket logging not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_OSS_BUCKET
Clouds: ALIBABA_CLOUD
FID: 60001542
FType: Alibaba Cloud OSS bucket logging not enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-oss-bucket-logging-not-enabled

## Description

Alibaba Cloud OSS buckets without logging enabled lack a comprehensive record of access and operational activities. This misconfiguration creates a blind spot in your cloud environment, making it difficult to detect, investigate, and respond to security incidents or unauthorized data access. Object Storage Service (OSS) logging is a fundamental security feature that captures detailed information about every request made to a bucket, including the requester's IP address, request type, and time of access. Disabling this feature means there is no audit trail for data interactions. In the event of a security breach or accidental data deletion, the absence of logs prevents administrators from identifying the source of the activity or determining the extent of the impact. This can lead to prolonged exposure, failed compliance audits, and an inability to meet regulatory requirements like GDPR or PCI DSS. The impact of this misconfiguration is a significant loss of visibility and forensic capability. Without access logs, suspicious patterns such as mass data exfiltration or unauthorized permission changes can go unnoticed for extended periods. Maintaining active logging ensures that you have the necessary telemetry to perform root cause analysis and maintain a robust security posture. To mitigate this risk, enable logging for all OSS buckets and direct the logs to a dedicated, secure destination bucket. Regularly review these logs using Alibaba Cloud Log Service (SLS) to monitor for anomalies. Additionally, implement lifecycle policies on the log files to ensure they are retained for a sufficient duration according to your organization's data retention policy.

## Remediation

Manual steps: Alibaba OSS Bucket Info - Manual remediation steps: Log in to Alibaba Cloud Portal Navigate to Object Storage Service Click on 'Buckets' in the left-side navigation pane and select the reported bucket Under 'Logging', click 'Logging' Under 'Logging' tab, toggle 'Logging' to 'Enabled' Select Target Bucket from list Enter a Target Prefix Click Save
