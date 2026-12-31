# GCP API key not restricting any specific API
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_API_KEYS
Clouds: GCP
FID: 60000653
FType: GCP API key not restricting any specific API
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-api-key-not-restricting-any-specific-api

## Description

Unrestricted Google Cloud Platform (GCP) API keys pose a significant security risk, enabling unauthorized access to various GCP services. These keys, often exposed unintentionally, allow malicious actors to perform actions without proper authentication. GCP API keys provide access to various services. Failing to restrict an API key to specific APIs means any application possessing the key can access all enabled APIs. This misconfiguration exposes sensitive data, allows unauthorized resource modifications, and facilitates lateral movement within the GCP environment, potentially leading to a full-blown compromise. The impact of this misconfiguration includes data breaches, service disruptions, and financial losses. Restricting API keys to only necessary APIs limits the potential damage from compromise, containing the blast radius of an attack. This best practice enhances security by adhering to the principle of least privilege. To mitigate this risk, implement granular access control for each API key. Define the specific APIs each key can access. Regularly review and revoke unused or overly permissive API keys. Consider using service accounts instead of API keys whenever possible, as they offer more robust security features and better auditing capabilities.

## Remediation

Manual steps: Google API Keys - Manual remediation steps: Log in to google cloud console Navigate to 'Credentials', Under service 'APIs & Services' In the section 'API Keys', Click on the reported 'API Key Name' In the 'Key restrictions' section go to 'API restrictions'. Select the 'Restrict key' and from the drop-down, choose an API. Click 'SAVE'. Note: Do not set 'API restrictions' to 'Google Cloud APIs', as this option allows access to all services offered by Google cloud.
