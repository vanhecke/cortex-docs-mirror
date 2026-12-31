# Azure Activity log alert for delete policy assignment does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000558
FType: Azure Activity log alert for delete policy assignment does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-delete-policy-assignment-does-not-exist

## Description

The absence of an activity log alert for 'Delete policy assignment' in cloud accounts leaves critical administrative actions undetected. Activity logs record administrative operations and service events within cloud environments. When an alert for 'Delete policy assignment' is not configured, any removal of a policy assignment, which governs resource configurations and compliance, goes unnoticed. An attacker or malicious insider could exploit this misconfiguration to delete critical security policies, such as those enforcing encryption, network segregation, or access controls, without generating an immediate notification. This could facilitate further unauthorized actions and escalate compromise. The impact of this misconfiguration is a significant blind spot in security monitoring, severely hindering incident response capabilities. Without timely alerts, detecting and reacting to unauthorized policy modifications becomes challenging, increasing the dwell time for potential breaches. A robust alert system for 'Delete policy assignment' is crucial for maintaining an auditable trail of administrative changes and ensuring continuous adherence to security baselines. To mitigate this risk, configure an activity log alert specifically for 'Delete policy assignment' operations. Ensure the alert triggers immediate notifications to security operations teams, allowing for prompt investigation and response to any suspicious or unauthorized policy deletions. Regularly review and validate that these critical alerts are active and correctly configured across all subscriptions and management groups to prevent misconfigurations from reoccurring.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Delete policy assignment (Microsoft.Authorization/policyAssignments)' and Other fields you can set based on your custom settings. Click on Create
