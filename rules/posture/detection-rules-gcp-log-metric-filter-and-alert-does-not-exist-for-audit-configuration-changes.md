# GCP Log metric filter and alert does not exist for Audit Configuration Changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_METRICS
Clouds: GCP
FID: 60000400
FType: GCP Log metric filter and alert does not exist for Audit Configuration Changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-metric-filter-and-alert-does-not-exist-for-audit-configuration-changes

## Description

Absence of a log metric filter and alert for Audit Configuration changes allows critical security events related to audit logging to go undetected, hindering effective security monitoring. Organizations without a log metric filter and alert for audit configuration changes risk an attacker modifying or disabling audit logging mechanisms without immediate detection. Such a misconfiguration allows a malicious actor to disable critical audit trails, preventing security teams from observing their activities. This creates a blind spot, facilitating undetected persistence or data exfiltration. The impact of this misconfiguration includes a severe reduction in forensic capabilities, making it difficult to investigate security incidents or understand the scope of a breach. Without proper alerting, compliance requirements related to audit trail integrity may not be met. Implementing these controls ensures that all activities remain auditable, supporting a robust incident response and maintaining the integrity of security operations. To mitigate this risk, ensure a log metric filter is established to specifically monitor for audit configuration changes, such as modifications to log sinks or audit policy settings. An associated alert should be configured to notify security personnel immediately upon detection of any such changes. This proactive measure ensures continuous visibility into the audit posture and safeguards against unauthorized modifications.

## Remediation

Sign in to GCP Console Navigate to 'Logs-based metrics' under the 'Logging' section. Click on 'CREATE METRIC'. Provide 'Metric Type' and 'Details'. In 'Filter selection', add filter as protoPayload.methodName="SetIamPolicy" AND protoPayload.serviceData.policyDelta.auditConfigDeltas:* Click on 'CREATE METRIC'. Under 'User-defined metrics' section, choose the metric you created in step 6 and click on the kebab menu (Vertical 3 dots) on the right side of the metrics Click on 'Create alert from metric'; it will navigate to 'Create alerting policy' under the section 'Monitoring'. Add the metric name created above if not auto-filled in the Monitoring filter. Choose an appropriate value for other alert condition parameters as desired. Then Click on 'NEXT' Configure all alert trigger settings as desired. Then Click on 'NEXT' Configure notifications as desired and provide an appropriate name for the alert policy. Then Click on 'NEXT' Click on 'CREATE POLICY'.
