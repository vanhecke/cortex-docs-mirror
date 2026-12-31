# GCP Log metric filter and alert does not exist for IAM custom role changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_METRICS
Clouds: GCP
FID: 60000399
FType: GCP Log metric filter and alert does not exist for IAM custom role changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-metric-filter-and-alert-does-not-exist-for-iam-custom-role-changes

## Description

The absence of a log metric filter and alert for changes to IAM custom roles can hinder the timely detection of unauthorized privilege escalation or modification within the environment. Monitoring activities related to custom 'IAM Roles' is crucial for maintaining a strong security posture. Without proper logging and alerting for 'role creation', 'deletion', and 'updating activities', malicious actors could stealthily modify permissions, grant themselves excessive privileges, or create new roles to bypass existing security controls. Such a misconfiguration allows attackers to establish persistence or expand their access undetected, potentially leading to broader system compromise or data exfiltration. The impact of this misconfiguration includes undetected unauthorized access, privilege escalation, and potential data breaches, as critical security changes remain unmonitored. Establishing a metric filter and alarm provides immediate visibility into 'IAM custom role changes', enabling rapid response to suspicious activity. This proactive monitoring ensures that any attempts to alter permissions are promptly identified, thereby upholding the principle of least privilege and strengthening overall access control. To mitigate this risk, it is recommended to create a log metric filter specifically designed to capture events related to 'IAM custom role changes', including 'creation', 'deletion', and 'updating activities'. Subsequently, configure an alert based on this metric filter to notify security teams immediately when such events occur. Regularly review and test these alerts to ensure their effectiveness in identifying unauthorized modifications to 'IAM custom roles'.

## Remediation

Sign in to GCP Console Navigate to 'Logs-based metrics' under the 'Logging' section. Click on 'CREATE METRIC'. Provide 'Metric Type' and 'Details'. In 'Filter selection', add filter as resource.type="iam_role" AND protoPayload.methodName = "google.iam.admin.v1.CreateRole" OR protoPayload.methodName="google.iam.admin.v1.DeleteRole" OR protoPayload.methodName="google.iam.admin.v1.UpdateRole" Click on 'CREATE METRIC'. Under 'User-defined metrics' section, choose the metric you created in step 6 and click on the kebab menu (Vertical 3 dots) on the right side of the metrics Click on 'Create alert from metric'; it will navigate to 'Create alerting policy' under the section 'Monitoring'. Add the metric name created above if not auto-filled in the Monitoring filter. Choose an appropriate value for other alert condition parameters as desired. Then Click on 'NEXT' Configure all alert trigger settings as desired. Then Click on 'NEXT' Configure notifications as desired and provide an appropriate name for the alert policy. Then Click on 'NEXT' Click on 'CREATE POLICY'.
