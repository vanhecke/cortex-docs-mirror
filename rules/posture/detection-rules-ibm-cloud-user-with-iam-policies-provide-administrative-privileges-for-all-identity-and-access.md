# IBM Cloud user with IAM policies provide administrative privileges for all Identity and Access enabled services
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_USER
Clouds: IBM_CLOUD
FID: 60000791
FType: IBM Cloud user with IAM policies provide administrative privileges for all Identity and Access enabled services
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-user-with-iam-policies-provide-administrative-privileges-for-all-identity-and-access

## Description

Users holding the 'Administrator' role across all Identity and Access enabled services can manage every resource in the account, because the policy names no service that would limit it. An access policy that grants a user 'Administrator' without naming a service, region, resource group, or instance is the broadest grant the platform offers. User accounts are reached through credentials that can be phished, reused across sites, or left active after someone changes role, so a single compromised sign-in is equivalent to handing over the account: the holder can create identities, rewrite access policies, and reach data far outside the person's actual responsibilities. Account-wide administrative access eliminates the containment that scoped policies provide. An attacker can establish persistence by creating new identities, disable logging and monitoring to conceal activity, move laterally into every service in the account, and delete resources together with their backups faster than the change is noticed. Replace the unscoped grant with policies that name the specific services a person needs, and prefer service-specific roles to 'Administrator'. Scope each policy to a single resource group or instance, grant elevated access through a group whose membership is reviewed on a fixed cadence, enforce multifactor authentication, and remove policies promptly when a user changes role or leaves.

## Remediation

Manual steps: IBM IAM User, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', click on 'Users' in the left panel. Select the user which is reported and you want to edit access for. Go to 'Access' tab and under the 'Access policies' section> Click on three dots on the right corner of a row for the policy which is having Administrator permission on 'All Identity and Access enabled services' Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
