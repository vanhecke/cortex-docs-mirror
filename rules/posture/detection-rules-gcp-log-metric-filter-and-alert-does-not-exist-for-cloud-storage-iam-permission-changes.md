# GCP Log metric filter and alert does not exist for Cloud Storage IAM permission changes
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_METRICS
Clouds: GCP
FID: 60000404
FType: GCP Log metric filter and alert does not exist for Cloud Storage IAM permission changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-metric-filter-and-alert-does-not-exist-for-cloud-storage-iam-permission-changes

## Description

Lack of a log metric filter and alert for Cloud Storage IAM permission changes obscures critical security events, potentially allowing unauthorized modifications to go undetected and increasing the risk of data compromise. Monitoring Cloud Storage IAM permission changes is crucial as a lack of visibility can lead to significant security risks. If an attacker compromises a user account or service, they could alter IAM permissions on Cloud Storage buckets or objects to gain unauthorized access, modify data, or delete information. This misconfiguration allows malicious activity to proceed unnoticed, hindering incident response capabilities. The impact of such a misconfiguration includes potential data exfiltration, data integrity compromise, and service disruption, leading to compliance violations and reputational damage. Implementing comprehensive monitoring for Cloud Storage IAM permission changes is a best practice, enabling rapid identification and remediation of unauthorized access, thereby safeguarding sensitive data. To mitigate this risk, implement a log metric filter specifically designed to detect IAM permission changes related to Cloud Storage resources. Configure an associated alert mechanism to promptly notify security personnel when these specific Cloud Storage IAM permission modification events occur, ensuring timely investigation and corrective action.

## Remediation

Sign in to GCP Console Navigate to 'Logs-based metrics' under the 'Logging' section. Click on 'CREATE METRIC'. Provide 'Metric Type' and 'Details'. In 'Filter selection', add filter as resource.type="gcs_bucket" AND protoPayload.methodName="storage.setIamPermissions" Click on 'CREATE METRIC'. Under 'User-defined metrics' section, choose the metric you created in step 6 and click on the kebab menu (Vertical 3 dots) on the right side of the metrics Click on 'Create alert from metric'; it will navigate to 'Create alerting policy' under the section 'Monitoring'. Add the metric name created above if not auto-filled in the Monitoring filter. Choose an appropriate value for other alert condition parameters as desired. Then Click on 'NEXT' Configure all alert trigger settings as desired. Then Click on 'NEXT' Configure notifications as desired and provide an appropriate name for the alert policy. Then Click on 'NEXT' Click on 'CREATE POLICY'.
