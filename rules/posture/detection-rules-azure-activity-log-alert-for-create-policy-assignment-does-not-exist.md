# Azure Activity log alert for Create policy assignment does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000375
FType: Azure Activity log alert for Create policy assignment does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-create-policy-assignment-does-not-exist

## Description

Absence of an activity log alert for 'Create policy assignment' leaves critical changes to policy assignments undetected, hindering timely security response and potentially allowing unauthorized modifications to governance controls. Activity Log is crucial for monitoring actions within the environment. Without an activity log alert specifically for 'Create policy assignment', any new policy assignments, whether legitimate or malicious, will not trigger immediate notification. An attacker who gains control could silently introduce a new policy assignment to weaken existing security controls, deploy backdoors, or facilitate data exfiltration, remaining undetected for extended periods. The misconfiguration significantly reduces visibility into modifications of an environment's governance framework. This can lead to a delayed response to unauthorized policy assignments, potentially enabling attackers to maintain persistence, escalate privileges, or deploy non-compliant resources. Implementing alerts ensures that any attempts to alter policy assignments are immediately flagged, allowing security teams to investigate and remediate swiftly. To mitigate this misconfiguration, establish an activity log alert specifically configured to detect 'Create policy assignment' operations. This ensures that any new policy assignment activity generates an immediate alert, enabling security teams to promptly review and validate the change. Proactive alerting provides essential insight into governance modifications, bolstering the overall security posture.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Create policy assignment (Microsoft.Authorization/policyAssignments)' and Other fields you can set based on your custom settings. Click on Create
