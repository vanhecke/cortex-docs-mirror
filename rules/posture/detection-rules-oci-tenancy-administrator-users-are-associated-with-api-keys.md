# OCI tenancy administrator users are associated with API keys
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_USER
Clouds: OCI
FID: 60000456
FType: OCI tenancy administrator users are associated with API keys
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-tenancy-administrator-users-are-associated-with-api-keys

## Description

Excessive privileges granted to OCI tenancy administrator users with associated API keys pose a significant security risk. These users possess the ability to perform any action within the tenancy, making API key compromise extremely damaging. Oracle Cloud Infrastructure (OCI) tenancy administrators require 'administrator' privileges to manage resources. Associating API keys with these accounts creates a single point of failure. If an API key is compromised, an attacker gains complete control of the tenancy, leading to data breaches, unauthorized resource modification, or even complete account takeover. A compromised API key for a tenancy administrator could result in catastrophic data loss, financial losses, and significant reputational damage. Limiting the scope of privileged access reduces the potential blast radius of a compromise. Employing the principle of least privilege mitigates risk. To remediate, remove API keys from all OCI tenancy administrator users. Instead, create dedicated service accounts with only the necessary permissions ('read', 'write', etc.) for specific tasks, and associate API keys with these service accounts. Regularly review and revoke unused API keys.

## Remediation

Manual steps: OCI IAM User - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'User management'. From the list of users, click the name of the reported user. Go to the 'API Keys' tab. In the list of API Keys, select the keys and then select 'Delete'. In the confirmation dialog, click 'Delete'.
