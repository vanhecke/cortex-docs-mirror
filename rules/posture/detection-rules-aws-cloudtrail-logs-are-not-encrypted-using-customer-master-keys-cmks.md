# AWS CloudTrail logs are not encrypted using Customer Master Keys (CMKs)
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDTRAIL_TRAIL
Clouds: AWS
FID: 60000005
FType: AWS CloudTrail logs are not encrypted using Customer Master Keys (CMKs)
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudtrail-logs-are-not-encrypted-using-customer-master-keys-cmks

## Description

AWS CloudTrail logs lacking encryption using Customer Master Keys (CMKs) expose sensitive operational data to unauthorized access. CloudTrail logs record all API calls made within an AWS account. Without CMK encryption, these logs, potentially containing sensitive credentials or configuration details, are vulnerable to data breaches if the underlying storage is compromised. Attackers could exploit this misconfiguration to gain unauthorized access to sensitive information and escalate privileges within the environment. Compromised CloudTrail logs lead to significant data breaches, impacting compliance, potentially resulting in regulatory fines and reputational damage. Encrypting logs with CMKs ensures data confidentiality, even if the storage is compromised, maintaining compliance and protecting sensitive operational information. This best practice is crucial for maintaining data integrity and mitigating the risk of data breaches. Implement CMK-based encryption for all CloudTrail logs. Regularly audit CloudTrail configurations to ensure encryption remains active and correctly configured. Consider integrating CloudTrail with other security services for enhanced monitoring and alert capabilities.

## Remediation

Manual steps: CloudTrail Trail - Manual remediation steps: Login to AWS Console and navigate to the 'CloudTrail' service. For each trail, under Configuration > Storage Location, select 'Yes' to 'Encrypt log files' setting Choose and existing KMS key or create a new one to encrypt the logs with.
