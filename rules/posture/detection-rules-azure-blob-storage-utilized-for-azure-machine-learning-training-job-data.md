# Azure Blob Storage utilized for Azure Machine Learning training job data
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001503
FType: Azure blob storage utilized for Azure machine learning training job data
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-blob-storage-utilized-for-azure-machine-learning-training-job-data

## Description

Misconfigured Azure Blob Storage accounts used for Azure Machine Learning training data present a significant risk of unauthorized access and data exposure. Inadequate security controls can compromise sensitive datasets, leading to intellectual property theft or regulatory non-compliance. Azure Blob Storage is commonly utilized for hosting large volumes of data critical for Azure Machine Learning training. Failing to implement robust security settings, such as proper network access controls or strong authentication, allows attackers to potentially access, modify, or delete crucial training datasets. Adversaries could leverage this misconfiguration to inject malicious data, tamper with models, or exfiltrate proprietary algorithms, undermining the integrity and confidentiality of machine learning operations. The impact of such a misconfiguration ranges from data breaches and operational disruption to financial penalties and reputational damage. Compromised machine learning models can lead to incorrect predictions or biased outcomes, affecting business decisions. Implementing security best practices ensures confidentiality, integrity, and availability of critical training data, protecting intellectual property and maintaining trust in AI-driven processes. To mitigate these risks, it is imperative to configure Azure Blob Storage with strong security controls. Enable data encryption at rest and in transit, restrict network access using firewalls and private endpoints, and enforce principle of least privilege through finely tuned access policies. Regularly review and audit access logs to detect and respond to suspicious activities promptly.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: For configuring Azure Blob Storage used in Azure Machine Learning training jobs, refer to the following link for Blob storage security recommendations: https://learn.microsoft.com/en-us/azure/storage/blobs/security-recommendations
