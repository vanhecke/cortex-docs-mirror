# OCI users customer secret keys have aged more than 90 days without being rotated
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_USER
Clouds: OCI
FID: 60000561
FType: OCI users customer secret keys have aged more than 90 days without being rotated
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-users-customer-secret-keys-have-aged-more-than-90-days-without-being-rotated

## Description

Unrotated Oracle Cloud Infrastructure (OCI) customer secret keys older than 90 days pose a significant security risk. These secret keys, if compromised, grant persistent access to OCI resources, potentially leading to data breaches or unauthorized modifications. These keys, used for authenticating with OCI services, remain vulnerable if not updated within 90 days. OCI IAM users utilize customer secret keys to access resources. Failing to rotate these keys according to best practices leaves them susceptible to compromise if leaked or compromised. Attackers could leverage these keys to gain unauthorized access to sensitive data and resources, leading to data breaches or service disruptions. The impact of not rotating keys includes potential data breaches, unauthorized access to sensitive resources, and disruption of OCI services. Regular key rotation minimizes the window of opportunity for attackers exploiting compromised keys. This mitigates the risk of prolonged unauthorized access, significantly reducing the impact of a potential breach. To remediate this misconfiguration, implement automated key rotation for all OCI IAM user customer secret keys within 90 days or less. Establish a robust key management system that enforces regular rotation schedules, ensuring that keys are automatically updated and old keys are revoked promptly. Regularly review and update access policies, and enforce the principle of least privilege to minimize the impact of compromised keys.

## Remediation

Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'User management'. From the list of users, click the name of the reported user. Go to the 'Customer secret keys' tab. Review the created date for each key. For keys older than 90 days, delete them.
