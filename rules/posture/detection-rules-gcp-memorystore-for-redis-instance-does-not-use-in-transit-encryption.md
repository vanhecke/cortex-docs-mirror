# GCP Memorystore for Redis instance does not use in transit encryption
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_MEMORYSTORE_INSTANCE
Clouds: GCP
FID: 60001525
FType: GCP Memorystore for Redis instance does not use in transit encryption
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-memorystore-for-redis-instance-does-not-use-in-transit-encryption

## Description

GCP Memorystore for Redis instances lacking in-transit encryption expose data during transmission, presenting a significant security risk. GCP Memorystore for Redis serves as a critical, fully managed in-memory data store. When in-transit encryption is not enabled, all data flowing between clients and Redis instances travels unencrypted over the network. This misconfiguration renders the transmitted data highly susceptible to man-in-the-middle attacks and packet sniffing, potentially leading to the compromise of sensitive information such as session tokens, personal data, or business secrets. The impact of this misconfiguration can result in severe data breaches, causing substantial financial losses, severe reputational damage, and non-compliance with various data protection regulations. Enabling in-transit encryption is a fundamental best practice that ensures data confidentiality, protecting critical information from unauthorized interception during its transmission across networks. To mitigate this risk, it is imperative to enable in-transit encryption for all Memorystore for Redis instances. Review existing configurations to confirm that robust encryption protocols are properly implemented, thereby securing data integrity and confidentiality throughout the entire data lifecycle.

## Remediation

In-transit encryption cannot be changed for existing Memorystore for Redis instances. A new Memorystore for Redis instance instance should be created. To create a new Memorystore for Redis instance with In-transit encryption , please refer to the steps below: Sign in to the Google Cloud Management Console. Navigate to the 'Memorystore for Redis' page Click on the 'CREATE INSTANCE' Provide all the other details as per the requirements Under 'Security', select the 'Enable in-transit encryption' checkbox Click on the 'CREATE INSTANCE'.
