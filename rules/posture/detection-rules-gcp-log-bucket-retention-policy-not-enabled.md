# GCP Log bucket retention policy not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000541
FType: GCP Log bucket retention policy not enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-bucket-retention-policy-not-enabled

## Description

GCP log buckets lacking retention policies are vulnerable to accidental or malicious data deletion, hindering security investigations and compliance efforts. This misconfiguration exposes sensitive audit logs to potential loss, impacting incident response capabilities. Cloud Storage buckets storing GCP activity logs should have retention policies enabled. Without this, logs can be deleted, either accidentally by administrators or intentionally by attackers seeking to cover their tracks. This leaves organizations unable to investigate security incidents effectively, impacting compliance audits and potentially leading to regulatory fines. The impact of this misconfiguration is the loss of crucial audit data, preventing effective security analysis and incident response. Retaining logs is critical for compliance, forensics, and security monitoring, enabling reconstruction of events and identification of threats. A robust retention policy ensures data is preserved for the required duration, supporting investigation and accountability. To mitigate this, enable retention policies on all GCP log buckets, specifying a retention period appropriate for regulatory and organizational needs. Regularly review and update these policies to maintain sufficient data for investigations while managing storage costs.

## Remediation

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: Log in to google cloud console Navigate to section 'Browser', Under 'Storage' Select the alerted log bucket In tab 'RETENTION', click on '+SET RETENTION POLICY' to set a retention policy Set a value for 'Retention period' in pop-up 'Set a retention policy' Click on 'SAVE'.
