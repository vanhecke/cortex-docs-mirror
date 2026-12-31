# GCP Memorystore for Redis instance not encrypted with CMEK
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_MEMORYSTORE_INSTANCE
Clouds: GCP
FID: 60001527
FType: GCP Memorystore for Redis instance not encrypted with CMEK
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-memorystore-for-redis-instance-not-encrypted-with-cmek

## Description

GCP Memorystore for Redis instances not encrypted with Customer-Managed Encryption Keys (CMEK) represent a significant security misconfiguration. Sensitive data within these in-memory data stores is then protected solely by platform-managed keys, which often do not meet stringent compliance and security requirements. GCP Memorystore for Redis offers a high-performance in-memory data store. Without CMEK, data encryption relies on platform-managed keys, potentially failing to meet organizational security or compliance mandates. This misconfiguration elevates the risk of unauthorized data access, as an attacker compromising infrastructure could bypass default encryption, leading to data exposure. Not employing CMEK can result in critical data exposure, leading to severe compliance penalties and reputational damage. Adopting CMEK ensures organizations maintain exclusive control over their encryption keys. This crucial security layer separates key management from the cloud provider, guaranteeing only authorized personnel with direct key access can decrypt sensitive information. To mitigate this risk, it is strongly recommended to encrypt all Memorystore for Redis instances using Customer-Managed Encryption Keys. Organizations should establish a policy requiring CMEK for all new and existing Redis instances, strengthening overall data protection and adherence to encryption standards.

## Remediation

Manual steps: Google Cloud Memorystore Instance - Manual remediation steps: Encryption cannot be changed for existing Memorystore for Redis instances. A new Memorystore for Redis instance should be created to use CMEK for encryption. To create a new Memorystore for Redis instance with CMEK encryption, please refer to the steps below: Sign in to the Google Cloud Management Console. Navigate to the 'Memorystore for Redis' page Click on the 'CREATE INSTANCE' Provide all the other details as per the requirements Under 'Security', under 'Encryption' select the 'Cloud KMS key' checkbox Select the KMS key you prefer Click on the 'CREATE INSTANCE'.
