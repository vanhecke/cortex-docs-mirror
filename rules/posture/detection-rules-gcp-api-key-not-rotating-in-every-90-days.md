# GCP API key not rotating in every 90 days
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_API_KEYS
Clouds: GCP
FID: 60000654
FType: GCP API key not rotating in every 90 days
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-api-key-not-rotating-in-every-90-days

## Description

GCP API keys older than 90 days pose a significant security risk, increasing the likelihood of unauthorized access and data breaches. The Google Cloud Platform (GCP) allows the creation of API keys for authentication. However, relying on long-lived API keys presents a substantial security risk. Compromised or leaked keys can grant attackers persistent access to sensitive data and resources. Failure to rotate keys regularly exacerbates this risk. Unrotated API keys can lead to data exfiltration, unauthorized modifications, and service disruptions. Rotating API keys regularly minimizes the impact of a compromised key, as its access is limited to a shorter timeframe. This is crucial for maintaining data integrity and confidentiality. Implement a process for regularly rotating API keys every 90 days or less. Utilize GCP's IAM roles and permissions to restrict access to only those users and services requiring access to specific keys. Consider using alternative authentication methods, such as service accounts, whenever feasible, to reduce reliance on API keys.

## Remediation

Manual steps: Google API Keys - Manual remediation steps: Log in to google cloud console Navigate to 'Credentials', Under service 'APIs & Services' In the section 'API Keys', Click on the reported 'API Key Name' Click on 'REGENERATE KEY' to rotate the API key On the pop-up window click on 'REPLACE KEY' Validate the Creation date once it is updated.
