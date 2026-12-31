# AWS IAM user has two active Access Keys
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_CREDENTIAL_REPORT
Clouds: AWS
FID: 60000045
FType: AWS IAM user has two active Access Keys
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-user-has-two-active-access-keys

## Description

AWS IAM users possessing two active access keys present a heightened security risk. An attacker gaining access to one key could leverage the second for broader compromise, even if the first key is revoked. This expands the attack surface and increases the potential for data breaches or unauthorized actions. The AWS IAM service allows users to manage access keys, which are credentials used to authenticate and authorize access to AWS resources. Maintaining two active access keys increases the likelihood of key compromise through loss, theft, or phishing. A compromised key grants attackers full access to the associated IAM user's permissions, potentially enabling them to modify or delete resources, exfiltrate data, or deploy malware. The impact of this misconfiguration is substantial, ranging from data breaches and service disruptions to complete account takeover. Limiting active access keys to one minimizes the consequences of a single key compromise. Revoking unused keys reduces the attack surface and improves overall security posture. To mitigate this risk, regularly review and revoke unused access keys. Implement a policy mandating the immediate deletion of access keys upon inactivity or suspicion of compromise. Employ strong password management practices and enforce multi-factor authentication to enhance account security.

## Remediation

Manual steps: AWS IAM Credential Report - Manual remediation steps: Sign in to the AWS Console and navigate to the 'IAM' service. Click on Users in the navigation pane. For the identified IAM user which has two active Access Keys, based on policies of your company, take appropriate action. Create another IAM user with the specific objective performed by the 2nd Access Key. Delete one of the unused Access Keys.
