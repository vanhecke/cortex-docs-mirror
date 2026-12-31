# GCP Storage log buckets have object versioning disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000148
FType: GCP Storage log buckets have object versioning disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-log-buckets-have-object-versioning-disabled

## Description

Storage log buckets in GCP lacking object versioning are susceptible to data loss or unauthorized modification. This misconfiguration leaves critical audit logs vulnerable to deletion or alteration, hindering incident response and compliance efforts. The GCP Storage service allows enabling object versioning for buckets. Disabling this feature removes the safeguard against accidental or malicious deletion of log files. Attackers could exploit this by deleting incriminating audit trails, obscuring malicious activity. Data loss compromises security posture and regulatory compliance. Without object versioning, irreplaceable audit logs can be permanently deleted, significantly impacting security investigations and forensics. Recovering from a compromise or auditing security events becomes extremely difficult. Enabling object versioning ensures data immutability, safeguarding against accidental or malicious data loss and modification. To mitigate this risk, ensure object versioning is enabled for storage log bucket.

## Remediation

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: Follow the below mentioned URL to enable object versioning on a bucket: https://cloud.google.com/storage/docs/using-object-versioning#set
