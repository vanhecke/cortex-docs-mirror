# GCP Log metric filter and alert does not exist for Project Ownership assignments/changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_METRICS
Clouds: GCP
FID: 60000408
FType: GCP Log metric filter and alert does not exist for Project Ownership assignments/changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-metric-filter-and-alert-does-not-exist-for-project-ownership-assignments-changes

## Description

Inadequate monitoring for project ownership assignments and changes within an environment poses a significant security misconfiguration, potentially allowing unauthorized modifications to critical resource control without detection. This oversight can lead to a critical blind spot in an organization's security posture. Project ownership grants extensive control over all resources within a project. Without continuous monitoring of these critical assignments, an attacker could silently gain full administrative control by modifying ownership, leading to unauthorized resource provisioning, data exfiltration, or service disruption. Such a compromise bypasses many other security controls, making it a high-impact attack vector. The impact of undetected project ownership changes can range from complete project compromise and data exfiltration to service outages and severe compliance violations. Implementing timely alerts provides crucial visibility into administrative actions, enabling security teams to swiftly investigate and respond to suspicious activity before significant damage occurs, thereby minimizing potential harm and maintaining operational integrity. To mitigate this misconfiguration, it is essential to configure log metric filters and associated alerts for all project ownership assignments and changes across the environment. This proactive measure ensures that any modifications to project ownership are immediately flagged, facilitating prompt investigation and rapid incident response to protect critical assets and enhance overall security.

## Remediation

Sign in to GCP Console Navigate to 'Logs-based metrics' under the 'Logging' section. Click on 'CREATE METRIC'. Provide 'Metric Type' and 'Details'. In 'Filter selection', add filter as (protoPayload.serviceName="cloudresourcemanager.googleapis.com") AND (ProjectOwnership OR projectOwnerInvitee) OR (protoPayload.serviceData.policyDelta.bindingDeltas.action="REMOVE" AND protoPayload.serviceData.policyDelta.bindingDeltas.role="roles/owner") OR (protoPayload.serviceData.policyDelta.bindingDeltas.action="ADD" AND protoPayload.serviceData.policyDelta.bindingDeltas.role="roles/owner") Click on 'CREATE METRIC'. Under 'User-defined metrics' section, choose the metric you created in step 6 and click on the kebab menu (Vertical 3 dots) on the right side of the metrics Click on 'Create alert from metric'; it will navigate to 'Create alerting policy' under the section 'Monitoring'. Add the metric name created above if not auto-filled in the Monitoring filter. Choose an appropriate value for other alert condition parameters as desired. Then Click on 'NEXT' Configure all alert trigger settings as desired. Then Click on 'NEXT' Configure notifications as desired and provide an appropriate name for the alert policy. Then Click on 'NEXT' Click on 'CREATE POLICY'.
