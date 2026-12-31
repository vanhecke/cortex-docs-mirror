# IBM Cloud user with IAM policies provide administrative privileges for Cloud Monitoring Service
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_USER
Clouds: IBM_CLOUD
FID: 60000795
FType: IBM Cloud user with IAM policies provide administrative privileges for Cloud Monitoring Service
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-user-with-iam-policies-provide-administrative-privileges-for-cloud-monitoring-service

## Description

Users holding the 'Administrator' role for the Cloud Monitoring service can read, modify, and delete the metrics, dashboards, and alert rules that reveal how workloads in the account are behaving. An access policy that grants a user 'Administrator' on Cloud Monitoring without narrowing the scope to a region, resource group, or service instance gives that person full control of the observability stack. User accounts are reached through credentials that can be phished, reused across sites, or left active after someone changes role, so an attacker who takes over the account can mute alert rules, remove notification channels, or drop the metric streams that would expose their activity. Loss of monitoring integrity degrades every control that depends on it. Suppressed alerts delay incident response, deleted dashboards and retention settings destroy the historical baseline needed to separate an attack from normal load, and silenced notification channels mean nobody is paged while an intrusion is under way. Assign users the least privileged role that supports their work, using 'Viewer' or a service-specific role in place of 'Administrator' wherever possible, and scope each policy to a single resource group or instance. Grant elevated access through a group whose membership is reviewed on a fixed cadence, enforce multifactor authentication, and remove policies promptly when a user changes role or leaves.

## Remediation

Manual steps: IBM IAM User, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', click on 'Users' in the left panel. Select the user which is reported and you want to edit access for. Go to 'Access' tab and under the 'Access policies' section, click on three dots on the right corner of a row for the policy which is having Administrator permission on 'IBM Cloud Monitoring' service. Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
