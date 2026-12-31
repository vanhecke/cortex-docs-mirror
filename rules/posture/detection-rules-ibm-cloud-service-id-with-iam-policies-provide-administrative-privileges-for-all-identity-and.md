# IBM Cloud Service ID with IAM policies provide administrative privileges for all Identity and Access enabled services
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_SERVICE_ID
Clouds: IBM_CLOUD
FID: 60000803
FType: IBM Cloud Service ID with IAM policies provide administrative privileges for all Identity and Access enabled services
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-service-id-with-iam-policies-provide-administrative-privileges-for-all-identity-and

## Description

Service IDs holding the 'Administrator' role across all Identity and Access enabled services can manage every resource in the account, because the policy names no service that would limit it. Service IDs authenticate applications and automation rather than people, and an access policy that grants 'Administrator' without naming a service, region, resource group, or instance is the broadest grant the platform offers. Service ID credentials are long-lived and frequently embedded in pipelines and container images, so a single leaked key is equivalent to handing over the account: the holder can create identities, rewrite access policies, and reach data in services the original workload never needed. Account-wide administrative access eliminates the containment that scoped policies provide. An attacker can establish persistence by minting new service IDs, disable logging and monitoring to conceal activity, move laterally into every service in the account, and delete resources together with their backups faster than the change is noticed. Replace the unscoped grant with policies that name the specific services a workload uses, and prefer service-specific roles to 'Administrator'. Scope each policy to a single resource group or instance, review service ID policies on a fixed cadence, rotate API keys, and remove identities that no longer serve an active workload.

## Remediation

Manual steps: IBM IAM Service ID, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', click on 'Service IDs' in the left panel. Select the Service ID that is reported and that you want to edit access for. Under the 'Access' tab, go to the 'Access policies' section > Click on three dots on the right corner of a row for the policy, which has administrator permission on 'All Identity and Access enabled services' Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
