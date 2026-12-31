# IBM Cloud Object Storage bucket is not enabled with IBM Cloud Monitoring
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_CLOUD_OBJECT_STORAGE_BUCKET
Clouds: IBM_CLOUD
FID: 60000780
FType: IBM Cloud Object Storage bucket is not enabled with IBM Cloud Monitoring
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-object-storage-bucket-is-not-enabled-with-ibm-cloud-monitoring

## Description

Object Storage buckets without monitoring enabled operate without visibility into request activity and usage patterns, leaving data access events unrecorded and undetectable. Object Storage monitoring captures request metrics and usage metrics that track read, write, and delete operations along with storage consumption trends across a bucket. When metrics_monitoring is not configured, or when request_metrics_enabled and usage_metrics_enabled are not set to true, activity against the bucket is not observed. This blind spot allows an adversary to exfiltrate, tamper with, or delete objects without generating telemetry that security teams can review, and it removes the baseline needed to recognize anomalous access such as sudden spikes in downloads or unexpected deletions. Absence of monitoring undermines incident detection, forensic investigation, and compliance reporting. Without request and usage metrics, unauthorized access or data loss can persist undetected for extended periods, increasing dwell time and the potential scope of a breach. Recorded metrics provide the evidence trail required to reconstruct events, measure impact, and satisfy audit obligations, making continuous monitoring a foundational control for data protection. Enable monitoring on every Object Storage bucket by configuring metrics_monitoring with request_metrics_enabled and usage_metrics_enabled set to true. Route the collected metrics to a centralized monitoring instance, define alerts for abnormal request volumes and deletion activity, and periodically review coverage to ensure new buckets inherit monitoring by default.

## Remediation

Manual steps: IBM Cloud Object Storage Bucket - Manual remediation steps: Log in to the IBM Cloud Console Click on Menu Icon and navigate to 'Resource list'. From the list of resources, select the object storage instance in which the reported bucket resides. Select the reported bucket and click on 'Observability' tab. Under 'Configure monitoring metrics' section, toggle on 'Usage metrics' and 'Request metrics'.
