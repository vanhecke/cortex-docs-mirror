# GCP API key not restricted to use by specified Hosts and Apps
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_API_KEYS
Clouds: GCP
FID: 60000664
FType: GCP API key not restricted to use by specified Hosts and Apps
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-api-key-not-restricted-to-use-by-specified-hosts-and-apps

## Description

Unrestricted Google Cloud Platform (GCP) API keys pose a significant security risk, enabling unauthorized access and data breaches. These keys, if exposed, can be easily misused by malicious actors. GCP API keys are used to authenticate requests to GCP services. Failing to restrict API key usage to specific hosts and applications allows anyone with access to the key to make requests, bypassing authentication mechanisms. This misconfiguration could lead to data exfiltration, service disruption, or unauthorized resource modification. The impact of this misconfiguration includes data breaches, service disruptions, and significant financial losses. Restricting API key access to trusted sources significantly reduces the attack surface and minimizes the potential damage from compromised keys. This is a crucial security best practice for protecting sensitive data and ensuring service availability. Mitigate this risk by restricting each GCP API key to only trusted hosts and applications. Implement strong access controls and regularly review and update the list of trusted entities. Consider using service accounts instead of API keys whenever possible for improved security.

## Remediation

Manual steps: Google API Keys - Manual remediation steps: Log in to google cloud console Navigate to 'Credentials', Under service 'APIs & Services' (Left Panel) In the section 'API Keys', Click on the reported 'API Key Name' In the 'Key restrictions' section, set the application restrictions to any of HTTP referrers, IP Adresses, Android Apps, iOS Apps. Click 'SAVE'. Note: Do not set 'HTTP referrers' to wild-cards (* or *.[TLD] or .[TLD]/). Do not set 'IP addresses' restriction to any overly permissive IP (0.0.0.0 or 0.0.0.0/0 or ::0 or ::/0)
