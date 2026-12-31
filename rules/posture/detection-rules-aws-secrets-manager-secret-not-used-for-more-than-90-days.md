# AWS Secrets Manager secret not used for more than 90 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_SECRETS_MANAGER_SECRET
Clouds: AWS
FID: 60000905
FType: AWS Secrets Manager secret not used for more than 90 days
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-secrets-manager-secret-not-used-for-more-than-90-days

## Description

Unaccessed AWS Secrets Manager secrets for over 90 days pose a significant security risk. These secrets, containing sensitive information like API keys and passwords, represent potential attack vectors if left unused and unmanaged. AWS Secrets Manager provides a secure storage service; however, secrets not accessed within the defined timeframe indicate potential misconfiguration. Unused secrets remain accessible, increasing the attack surface and the likelihood of unauthorized access or data breaches. Attackers could exploit these secrets to gain privileged access to sensitive systems and data. The impact of this misconfiguration includes potential data breaches, unauthorized access to applications and services, and compromised accounts. Regularly reviewing and deleting unused secrets reduces the organization's attack surface, minimizing the risk of exploitation and improving overall security posture. To mitigate this risk, implement a process to regularly identify and rotate secrets. Automate the deletion of secrets not accessed for 90 days or longer. Establish clear policies and procedures for secret creation, usage, and deletion.

## Remediation

Manual steps: AWS Secrets Manager Secret - Manual remediation steps: To delete an unused AWS Secrets Manager secret, perform the following actions: Sign in to the AWS Management Console Select the region from the dropdown in the top right corner where the alert is generated In the Navigation Panel on the left, Select 'All services' and under 'Security, Identity, & Compliance', select 'Secrets Manager' Select the reported Secrets Manager secret In the Secret details section, choose 'Actions', and then choose 'Delete secret' In the Disable secret and schedule deletion dialog box, in Waiting period, enter the number of days to wait before the deletion becomes permanent. Choose 'Schedule deletion'
