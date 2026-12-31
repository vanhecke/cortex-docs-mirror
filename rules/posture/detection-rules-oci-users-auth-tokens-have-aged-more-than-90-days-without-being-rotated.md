# OCI users Auth Tokens have aged more than 90 days without being rotated
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_USER
Clouds: OCI
FID: 60000562
FType: OCI users Auth Tokens have aged more than 90 days without being rotated
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-users-auth-tokens-have-aged-more-than-90-days-without-being-rotated

## Description

Unrotated Oracle Cloud Infrastructure (OCI) user authentication tokens older than 90 days pose a significant security risk. These tokens, if compromised, grant persistent access to OCI resources, potentially leading to data breaches or unauthorized modifications. OCI IAM user authentication tokens are used to authenticate users and applications accessing OCI services. Failing to rotate these tokens regularly leaves them vulnerable to theft or exploitation. Compromised tokens enable attackers to perform various malicious actions, including data exfiltration, resource manipulation, and lateral movement within the cloud environment. The impact of this misconfiguration is substantial, ranging from data loss and service disruption to complete account takeover. Regular token rotation significantly reduces the window of opportunity for attackers to exploit compromised credentials. Implementing a robust password rotation policy is crucial for maintaining the security posture of the OCI environment. To mitigate this risk, enforce a mandatory rotation policy for all OCI user authentication tokens. Implement automated token rotation mechanisms, setting a maximum token age of 90 days or less. Regularly audit user activity and token usage to detect and respond to suspicious behavior promptly.

## Remediation

Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'User management'. From the list of users, click the name of the reported user. Go to the 'Auth tokens' tab. Review the created date for each Auth token. For tokens older than 90 days, delete them.
