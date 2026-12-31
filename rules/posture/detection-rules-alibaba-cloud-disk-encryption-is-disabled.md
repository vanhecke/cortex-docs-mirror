# Alibaba Cloud disk encryption is disabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_DISK
Clouds: ALIBABA_CLOUD
FID: 60000328
FType: Alibaba Cloud disk encryption is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-disk-encryption-is-disabled

## Description

Unencrypted Alibaba Cloud disks expose sensitive data to unauthorized access and compromise. This significantly increases the risk of data breaches and non-compliance with data protection regulations. Alibaba Cloud's disk encryption service protects data at rest by encrypting the disk volume. Disabling this feature leaves data vulnerable to theft or unauthorized modification if the host system is compromised. Attackers with physical or virtual access to the system could easily extract sensitive information. The impact of this misconfiguration is the potential exposure of sensitive data, leading to data breaches, regulatory fines, and reputational damage. Encrypting disks is a fundamental security best practice that minimizes the impact of data breaches by rendering the data unreadable without the decryption key. To mitigate this risk, enable encryption for all Alibaba Cloud disks. Regularly review disk encryption settings to ensure that all new and existing disks are protected. Implement robust key management practices to securely manage and control access to encryption keys.

## Remediation

Alibaba Cloud disk can only be encrypted at the time of disk creation. So to resolve this alert, create a new disk with encryption and then migrate all required disk data from the reported disk to this newly created disk. To create an Alibaba Cloud disk with encryption: Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, click on 'Disks' which is under 'Storage & Snapshots' Click on 'Create Disk' Check the 'Disk Encryption' box in the 'Disk' section Click on 'Preview Order' make sure parameters are chosen correctly Click on 'Create', After you create a disk, attach that disk to other resources per your requirements.
