# Alibaba Cloud ActionTrail logging is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ACTION_TRAIL
Clouds: ALIBABA_CLOUD
FID: 60000363
FType: Alibaba Cloud ActionTrail logging is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-actiontrail-logging-is-disabled

## Description

ActionTrail logging disabled on Alibaba Cloud exposes the environment to significant security risks. Disabling this crucial security feature prevents the recording of API calls, hindering incident response and compliance efforts. ActionTrail is a service that logs API calls made within an Alibaba Cloud account. Disabling logging eliminates the audit trail of all actions, making it impossible to detect unauthorized access, malicious activities, or misconfigurations. Attackers can exploit this lack of visibility to perform actions undetected, leading to data breaches or account compromise. The impact of a disabled ActionTrail is severe, ranging from difficulty in investigating security incidents to failing compliance audits. Without logs, pinpointing the source and extent of a compromise becomes extremely difficult, increasing recovery time and potential damage. Enabling ActionTrail logging ensures a complete record of all activity, facilitating rapid incident response and effective security monitoring. To mitigate this risk, immediately enable ActionTrail logging for all Alibaba Cloud accounts. Configure retention policies to retain logs for an appropriate duration based on regulatory requirements and organizational needs. Regularly review logs for suspicious activity and implement automated alerts for critical events.

## Remediation

Manual steps: Alibaba Action Trail - Manual remediation steps: Log in to Alibaba Cloud Portal Go to ActionTrail In the left navigation pane, click on 'Trail List' Click on reported trail In the upper right corner of the configuration page, move the slider to the right to start logging for the trail. Click on 'Save changes'
