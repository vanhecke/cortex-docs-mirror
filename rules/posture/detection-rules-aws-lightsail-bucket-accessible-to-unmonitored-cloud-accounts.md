# AWS Lightsail bucket accessible to unmonitored cloud accounts
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LIGHTSAIL_STORAGE_BUCKET
Clouds: AWS
FID: 60001533
FType: AWS Lightsail bucket accessible to unmonitored cloud accounts
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lightsail-bucket-accessible-to-unmonitored-cloud-accounts

## Description

AWS Lightsail buckets with permissions granted to unmonitored cloud accounts pose a significant security risk. These buckets, offering internet-accessible storage, could be compromised if unauthorized accounts gain access. Lightsail buckets provide object storage, allowing data retrieval from anywhere. Granting 'read' access to unmonitored cloud accounts introduces a substantial risk. Attackers might exploit this misconfiguration to exfiltrate sensitive data or inject malicious content, potentially leading to data breaches or system compromise. To mitigate this risk, restrict access to Lightsail buckets to only explicitly trusted and monitored cloud accounts. Only trusted and monitored cloud accounts should possess the necessary permissions. Regularly review and audit bucket permissions, revoking access for any unmonitored or untrusted accounts. Implement robust monitoring and alerting to detect any unauthorized access attempts.

## Remediation

Manual steps: AWS Lightsail Storage Bucket - Manual remediation steps: Sign in to the Lightsail console https://lightsail.aws.amazon.com/ In the left navigation pane, choose Storage Under Buckets, select the reported bucket Click on the Permissions Scroll down to the Cross-account access section. Locate the AWS account(s) that have been granted access. Click on the trash/bin icon next to the account ID to remove it.
