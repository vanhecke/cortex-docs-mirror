# AWS Access key enabled on root account
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_ACCOUNT_SUMMARY
Clouds: AWS
FID: 60000006
FType: AWS Access key enabled on root account
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-access-key-enabled-on-root-account

## Description

Root accounts with enabled access keys pose a significant security risk. Compromising a root account access key grants complete control over all AWS services and resources. AWS Identity and Access Management (IAM) manages user access to AWS services. Enabling access keys on a root account is a misconfiguration because root accounts inherently possess extensive privileges. A compromised access key allows attackers complete control, leading to data breaches, service disruptions, and financial losses. The impact of this misconfiguration is catastrophic; attackers gain unrestricted access to all AWS resources, potentially leading to complete account takeover. Best practices dictate that root accounts should only be used for administrative tasks and should never have active access keys. Mitigate this risk by immediately disabling access keys on the root account. Implement multi-factor authentication (MFA) for all users, including the root account. Create and use IAM users with least privilege access for all day-to-day operations. Regularly rotate IAM access keys for all users.

## Remediation

Sign in to AWS Console as the root user. Click root account name and on the top right select 'Security Credentials' from the dropdown. For each key in 'Access Keys', click on "X" to delete the keys.
