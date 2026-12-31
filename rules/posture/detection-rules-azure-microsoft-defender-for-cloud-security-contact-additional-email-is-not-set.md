# Azure Microsoft Defender for Cloud security contact additional email is not set
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000092
FType: Azure Microsoft Defender for Cloud security contact additional email is not set
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-security-contact-additional-email-is-not-set

## Description

Azure Microsoft Defender for Cloud lacks configured additional security contact emails, hindering timely threat response. Microsoft Defender for Cloud utilizes email notifications for high-severity alerts. Without additional contact emails, only subscription owners receive alerts. This misconfiguration creates a single point of failure; if the owner is unavailable or compromised, alerts go unnoticed, delaying incident response and potentially leading to successful attacks or data breaches. A delayed response to high-severity alerts increases the dwell time of attackers within the environment. This can result in significant data loss, financial damage, reputational harm, and regulatory non-compliance. Configuring additional contact emails ensures multiple individuals are notified, providing redundancy and faster response times. To mitigate this risk, add at least one additional email address to the security contact settings within Microsoft Defender for Cloud. Ensure these emails belong to individuals with appropriate security roles and response capabilities. Regularly review and update these contacts to reflect personnel changes and maintain effective communication during security incidents.

## Remediation

Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' Click on the subscription name Click on 'Email notifications' Enter a valid security contact email address (or multiple addresses separated by commas) in the 'Additional email addresses' field Select 'Save'
