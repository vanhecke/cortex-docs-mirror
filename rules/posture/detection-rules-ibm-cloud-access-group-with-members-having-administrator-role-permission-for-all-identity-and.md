# IBM Cloud Access group with members having administrator role permission for All Identity and Access enabled services
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_ACCESS_GROUP; IBM_IAM_ACCESS_GROUP_MEMBER; IBM_IAM_POLICY
Clouds: IBM_CLOUD
FID: 60000802
FType: IBM Cloud Access group with members having administrator role permission for All Identity and Access enabled services
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-access-group-with-members-having-administrator-role-permission-for-all-identity-and

## Description

IBM Cloud Access groups granted the 'Administrator' role across all Identity and Access enabled services extend full administrative control to every member of the group, including users, service IDs, and trusted profiles. Access groups simplify permission management by binding a single access policy to a collection of identities. When such a policy targets all Identity and Access enabled services without narrowing the scope to a region, resource group, or service instance, each member inherits unrestricted authority over the entire account. An adversary who compromises any one member credential, or an insider added to the group, immediately gains the ability to create identities, alter policies, and disable security controls across every service. The misconfiguration removes any meaningful boundary on blast radius. A single compromised identity escalates into full account takeover, allowing data held in storage and database services to be read or destroyed, audit trails to be tampered with, and persistence to be established through newly created credentials. Group membership changes are easy to overlook, so excessive privilege spreads silently as the group grows. Restrict the group policy to the specific services, resource groups, and instances its members genuinely need rather than all Identity and Access enabled services. Where 'Administrator' rights are genuinely required, scope them to a single service, grant them through a dedicated group with minimal membership, review that membership on a regular cadence, and remove identities that no longer require elevated rights.

## Remediation

Manual steps: IBM IAM Access Group, IBM IAM Access Group Member, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', click on 'Access groups' in the left panel. Select the access group which is reported in the alert. Review and remove Users/Service IDs/Trusted profiles from the access group. Refer below link for removing the Member from the access group: https://cloud.ibm.com/docs/account?topic=account-assign-access-resources&interface=ui#removing-access-console OR To remove the overly permissible policy from the access group: Go to 'Access' tab and click on three dots on the right corner of a row for the policy which is having administrator permission on 'All Identity and Access enabled services'. Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
