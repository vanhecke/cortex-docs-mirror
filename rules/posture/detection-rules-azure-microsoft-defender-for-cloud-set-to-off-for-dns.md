# Azure Microsoft Defender for Cloud set to Off for DNS
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000689
FType: Azure Microsoft Defender for Cloud set to Off for DNS
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-set-to-off-for-dns

## Description

Azure Defender for Cloud's DNS setting being disabled presents a significant security risk. Disabling this feature leaves your DNS infrastructure vulnerable to various attacks, including DNS amplification and cache poisoning. Azure Defender for Cloud's DNS setting enhances security by monitoring DNS queries and detecting malicious activity. Disabling it prevents detection of suspicious DNS traffic, potentially leading to data breaches, denial-of-service attacks, and compromised virtual machines. Attackers could exploit this misconfiguration to redirect traffic or infiltrate your network undetected. The impact of this misconfiguration is a compromised security posture, exposing your organization to various cyber threats. Enabling this setting provides crucial threat detection and response capabilities, improving the overall security of your DNS infrastructure and reducing your attack surface. Proactive monitoring is vital for maintaining a strong security baseline. To mitigate this risk, ensure Azure Defender for Cloud is enabled for DNS. Regularly review your Azure security settings, and promptly address any misconfigurations. This proactive approach ensures the timely detection and response to any potential security incidents.

## Remediation

For customers who are using Microsoft Defender for Servers Plan 2: Go to Microsoft Defender for Cloud Select Environment Settings Click on the subscription name Select the Defender plans Ensure Status is set to On for Servers Plan 2 For customers who are using Microsoft Defender for Servers Plan 1: Go to Microsoft Defender for Cloud Select Environment Settings Click on the subscription name Select the Defender plans Ensure Status is set to On for DNS.
