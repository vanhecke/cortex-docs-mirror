# AWS Config fails to deliver log files
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CONFIG_SERVICE_CONFIGURATION_RECORDER
Clouds: AWS
FID: 60000210
FType: AWS Config fails to deliver log files
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-config-fails-to-deliver-log-files

## Description

AWS Config's failure to deliver log files to the designated S3 bucket indicates a misconfiguration impacting security monitoring. This prevents the collection of crucial configuration data, hindering threat detection and compliance efforts. The AWS Config service relies on an IAM role to write logs to the specified S3 bucket. Without the necessary permissions within that role, AWS Config cannot upload logs. This lack of logging creates a blind spot, allowing unauthorized changes or malicious activity to go undetected. Attackers could exploit this gap to maintain persistence or exfiltrate data without triggering alerts. The impact of this misconfiguration is a significant reduction in visibility into the AWS environment's configuration. This lack of monitoring significantly increases the risk of undetected breaches and misconfigurations. Maintaining a complete audit trail through proper log delivery is critical for security posture management, incident response, and compliance audits. To mitigate this, ensure the IAM role assumed by AWS Config possesses the necessary permissions for the target S3 bucket. Regularly verify the role's permissions and the delivery of logs to the S3 bucket. Implement automated monitoring of AWS Config's log delivery status and alert on failures to ensure timely detection and remediation.

## Remediation

Manual steps: AWS Config Service Configuration Recorder - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to the AWS Config Dashboard Go to 'Settings' (Left Pane) In 'AWS Config role' section, 'Choose a role from your account' option and provide a unique name for new IAM role for the 'Role name' box; which does have permission to access S3 bucket. Click Save
