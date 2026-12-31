# IBM Cloud Service ID with IAM policies provide administrative privileges for Activity Tracker Service
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_SERVICE_ID
Clouds: IBM_CLOUD
FID: 60000807
FType: IBM Cloud Service ID with IAM policies provide administrative privileges for Activity Tracker Service
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-service-id-with-iam-policies-provide-administrative-privileges-for-activity-tracker

## Description

Service IDs holding the 'Administrator' role for the Activity Tracker service can read, alter, and delete the audit records that document activity across the account. Service IDs authenticate applications and automation rather than people, and an access policy that grants 'Administrator' on Activity Tracker without narrowing the scope to a region, resource group, or service instance hands the holder full control of the audit trail. Service ID credentials are long-lived and frequently embedded in pipelines and container images, so a leaked key gives an adversary the ability to disable event routing or erase the very records that would reveal the intrusion. Compromise of the audit service undermines every other detection that depends on it. Deleted or suppressed events break incident reconstruction, hide lateral movement, and remove the evidence required for forensic and regulatory review, letting an attacker operate with no reliable record of what occurred. Grant service IDs only the roles their workload needs, using 'Viewer' or a service-specific role in place of 'Administrator' wherever possible, and scope each policy to a single resource group or instance. Review service ID policies on a fixed cadence, rotate API keys, and remove identities that no longer serve an active workload. Prefer short-lived credentials where the platform supports them.

## Remediation

Manual steps: IBM IAM Service ID, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', and click on 'Service IDs' in the left panel. Select the Service ID which is reported and you want to edit access for. Under the 'Access' tab, go to the 'Access policies' section, click on the three dots on the right corner of a row for the policy which is having Administrator permission on 'IBM Cloud Activity Tracker' service. Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
