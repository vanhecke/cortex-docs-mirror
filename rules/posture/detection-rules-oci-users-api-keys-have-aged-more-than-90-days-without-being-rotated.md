# OCI users API keys have aged more than 90 days without being rotated
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_USER
Clouds: OCI
FID: 60000455
FType: OCI users API keys have aged more than 90 days without being rotated
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-users-api-keys-have-aged-more-than-90-days-without-being-rotated

## Description

Untrusted users with API keys older than 90 days pose a significant security risk to Oracle Cloud Infrastructure (OCI). These keys could be compromised, granting unauthorized access to sensitive resources. The policy monitors IAM API keys, specifically their age. Failing to regularly rotate API keys leaves OCI resources vulnerable. Compromised keys could enable attackers to perform various malicious actions, including data exfiltration, resource modification, or even complete account takeover. A misconfiguration involving aged API keys results in prolonged exposure to potential attacks. Regular rotation minimizes the window of opportunity for attackers exploiting a compromised key. This best practice enhances security posture and minimizes the impact of any potential breach. Remediate this misconfiguration by implementing a process to rotate API keys every 90 days or less. Consider using automation tools to schedule and enforce this rotation, minimizing the manual effort and improving consistency. Regularly review and revoke unused API keys as well.

## Remediation

Manual steps: OCI IAM User - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'User management'. From the list of users, click the name of the reported user. Go to the 'API Keys' tab. Review the created date for each API key. For keys older than 90 days, delete them.
