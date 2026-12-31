# Alibaba Cloud OSS bucket server-side encryption is disabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_OSS_BUCKET
Clouds: ALIBABA_CLOUD
FID: 60000358
FType: Alibaba Cloud OSS bucket server-side encryption is disabled
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-oss-bucket-server-side-encryption-is-disabled

## Description

Alibaba Cloud OSS buckets without server-side encryption enabled risk unauthorized data access. This misconfiguration exposes sensitive data stored within the buckets to potential attackers. Object Storage Service (OSS) buckets offer server-side encryption as a crucial security feature. Disabling this setting means data at rest is not encrypted, increasing the likelihood of data breaches if the underlying storage is compromised. Attackers could gain access to sensitive information, leading to data theft, regulatory fines, and reputational damage. The impact of this misconfiguration is the exposure of sensitive data stored in the OSS bucket. Maintaining server-side encryption ensures that even if an attacker gains access to the storage infrastructure, the data remains encrypted and unreadable. This is a critical security best practice for protecting data confidentiality. To mitigate this risk, ensure server-side encryption is enabled for all OSS buckets. Regularly audit OSS bucket configurations to verify that encryption remains active and properly configured. Implement strong access control lists (ACLs) to further restrict access to only authorized users and applications.

## Remediation

Manual steps: Alibaba OSS Bucket Info - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Object Storage Service In the left-side navigation pane, click on the reported bucket In the 'Basic Settings' tab, In the 'Server-side Encryption' Section, Click on 'Configure' For 'Bucket Encryption' field, Set either 'KMS' or 'AES256' encryption instead of 'None' Click on 'Save'
