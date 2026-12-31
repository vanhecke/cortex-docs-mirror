# Azure Microsoft Defender for Cloud email notification for subscription owner is not set
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000097
FType: Azure Microsoft Defender for Cloud email notification for subscription owner is not set
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-email-notification-for-subscription-owner-is-not-set

## Description

Azure subscriptions lacking email notifications for security alerts from Microsoft Defender for Cloud represent a significant security risk. This misconfiguration prevents subscription owners from receiving timely alerts about potential threats and compromises. Microsoft Defender for Cloud's email notification setting allows subscription owners to receive alerts about detected security issues within their Azure environment. Failure to enable this setting means crucial security information is not relayed to those responsible for responding to incidents. Attackers could exploit this lack of notification to remain undetected for extended periods, potentially leading to data breaches, unauthorized access, and significant financial losses. The impact of this misconfiguration is the delayed or complete absence of critical security alerts. Prompt notification allows for faster response times, reducing the window of opportunity for attackers and minimizing the potential impact of a security incident. Implementing this best practice ensures that responsible parties are informed immediately, enabling proactive mitigation efforts. To remediate this, ensure that email notifications are enabled for all Azure subscriptions within Microsoft Defender for Cloud. Verify that the appropriate subscription owner email addresses are correctly configured to receive these alerts. Regularly test the notification system to ensure it's functioning correctly and that emails are delivered without issue.

## Remediation

Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' Click on the subscription name Click on 'Email notifications' In the drop down of the 'All users with the following roles' field select 'Owner' Select 'Save'
