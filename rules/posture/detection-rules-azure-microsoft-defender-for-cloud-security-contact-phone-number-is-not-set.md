# Azure Microsoft Defender for Cloud security contact phone number is not set
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000093
FType: Azure Microsoft Defender for Cloud security contact phone number is not set
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-security-contact-phone-number-is-not-set

## Description

Azure subscriptions lacking a security contact phone number in Microsoft Defender for Cloud represent a significant security risk. This misconfiguration prevents timely alerts for compromised resources, hindering incident response. Microsoft Defender for Cloud relies on contact information to deliver critical alerts regarding detected threats and security issues within your Azure environment. Without a designated phone number, notifications regarding potential breaches or compromised 'Virtual Machines' may be missed, significantly delaying response times and increasing the potential impact of an attack. This delay allows attackers more time to escalate privileges or exfiltrate sensitive data. The impact of this misconfiguration is a delayed or entirely missed response to security incidents. Prompt notification is crucial for effective incident response, enabling faster containment and remediation of threats. Establishing a reliable contact method ensures that security teams are immediately alerted to critical events, minimizing the potential for data breaches or service disruptions. To mitigate this risk, ensure a valid security contact phone number is configured for each Azure subscription within Microsoft Defender for Cloud settings. Regularly verify the accuracy of this contact information and test alert delivery mechanisms to ensure functionality. Consider multiple contact methods for redundancy.

## Remediation

Use below Azure CLI example command to create new contact with phone number details for Azure Microsoft Defender for Cloud, az security contact create -n "default1" --email 'john@contoso.com' --phone '214275-4038' --alert-notifications 'on' --alerts-admins 'on' For more information: https://docs.microsoft.com/en-us/cli/azure/security/contact?view=azure-cli-latest
