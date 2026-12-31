# Alibaba Cloud ActionTrail log OSS bucket is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_OSS_BUCKET
Clouds: ALIBABA_CLOUD
FID: 60000361
FType: Alibaba Cloud ActionTrail log OSS bucket is publicly accessible
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-actiontrail-log-oss-bucket-is-publicly-accessible

## Description

Publicly accessible Alibaba Cloud OSS buckets storing ActionTrail logs pose a significant security risk. These buckets contain sensitive audit data, making them a prime target for unauthorized access and data breaches. ActionTrail logs record all API calls made within your Alibaba Cloud environment. Storing these logs in a publicly accessible OSS bucket exposes sensitive information about your infrastructure and operations. An attacker could exploit this misconfiguration to gain valuable insights into your systems, potentially leading to account compromise or data exfiltration. A data breach resulting from this misconfiguration could expose sensitive audit data, impacting compliance and potentially leading to regulatory fines. Maintaining the privacy of ActionTrail logs is crucial for maintaining operational security and regulatory compliance. Private buckets ensure only authorized users and applications can access sensitive data. To mitigate this risk, ensure all OSS buckets storing ActionTrail logs are configured with private access. Implement strong access controls using Alibaba Cloud Identity and Access Management (IAM) to restrict access to only authorized users and applications. Regularly review and update access permissions to minimize the attack surface.

## Remediation

Manual steps: Alibaba OSS Bucket Info - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Object Storage Service In the left-side navigation pane, click on the reported bucket In the 'Basic Settings' tab, In the 'Access Control List (ACL)' Section, Click on 'Configure' For 'Bucket ACL' field, Choose 'Private' option Click on 'Save'
