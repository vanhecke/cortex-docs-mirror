# Azure Microsoft Defender for Cloud security alert email notifications is not set

ID: posture/detection-rules-azure-microsoft-defender-for-cloud-security-alert-email-notifications-is-not-set
Severity: Informational
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure subscriptions lacking configured email notifications for Microsoft Defender for Cloud alerts represent a significant security risk. Failure to receive these alerts prevents timely detection and response to critical security events within the environment. Microsoft Defender for Cloud provides crucial security monitoring and alerting capabilities. Disabling email notifications prevents security teams from receiving prompt alerts about potential breaches, misconfigurations, or malicious activities. This delay can lead to compromised data, system outages, and significant financial losses. Untrusted actors could exploit vulnerabilities before they are detected. The impact of this misconfiguration is the delayed or missed detection of security incidents. Prompt notification is crucial for maintaining a strong security posture and minimizing the impact of attacks. Proactive awareness enables swift remediation, reducing dwell time and the potential damage caused by malicious activity. To mitigate this risk, enable email notifications within Microsoft Defender for Cloud for each Azure subscription. Configure email recipients to include relevant security personnel. Regularly review and update the notification settings to ensure accuracy and effectiveness. Verify that email delivery is functioning correctly.

## Response

Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' Click on the subscription name Click on 'Email notifications' Under 'Notification types', check the check box next to Notify about alerts with the following severity (or higher): and select High from the drop down menu Select 'Save'
