# Azure Active Directory Guest users found
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_ACTIVE_DIRECTORY_USER
Clouds: AZURE
FID: 60000447
FType: Azure Active Directory Guest users found
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-active-directory-guest-users-found

## Description

Azure Active Directory guest users without a business need represent a significant security risk. Guest accounts, if not properly managed, create potential attack vectors for malicious actors. Azure Active Directory's B2B collaboration feature enables inviting external users as guests. However, excessive or unnecessary guest accounts increase the attack surface. Untrusted users with access can potentially compromise sensitive data or resources, leading to data breaches or service disruptions. Failure to adhere to best practices regarding guest account management increases the risk of unauthorized access and lateral movement within the cloud environment. The impact of this misconfiguration could be severe, including data breaches, unauthorized access to sensitive information, and disruption of services. Maintaining a minimal number of guest accounts reduces the overall risk profile. A strong justification and rigorous review process should be enforced for every guest account created. To mitigate this risk, implement strict policies governing the creation and lifecycle management of guest accounts. Regularly review existing guest accounts, removing inactive or unnecessary ones. Enforce strong password policies and multi-factor authentication for all guest accounts. Utilize Azure's built-in auditing capabilities to monitor guest account activity and detect any suspicious behavior.

## Remediation

Manual steps: Azure Active Directory User - Manual remediation steps: Log in to the Azure Portal Go to 'Azure Active Directory' (Left Panel) Click on 'Users' under 'Manage' Search for reported user in search pane Select on check box for the reported user Click on 'Delete user' in top pane Select 'OK' to confirm Note: Verify impact caused by deleting Guest user
