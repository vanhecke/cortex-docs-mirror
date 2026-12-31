# AWS FSX Windows filesystem is not configured with file access auditing
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_FSX_FILE_SYSTEM
Clouds: AWS
FID: 60001484
FType: AWS FSX Windows filesystem is not configured with file access auditing
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-fsx-windows-filesystem-is-not-configured-with-file-access-auditing

## Description

AWS FSx for Windows File Server instances lacking File Access Auditing are vulnerable to unauthorized access and data breaches. Failure to configure 'FileAccessAuditLogLevel' and 'FileShareAccessAuditLogLevel' prevents tracking of file system activity. The AWS FSx Windows File Server service allows granular control over auditing file and share access. However, omitting this configuration leaves access attempts, both successful and failed, unlogged. This lack of visibility hinders incident response and compromises the ability to detect and respond to malicious activity or insider threats. The impact of this misconfiguration includes undetected data exfiltration, unauthorized modifications, and difficulties in compliance audits. Comprehensive auditing is crucial for maintaining data integrity, ensuring accountability, and meeting regulatory requirements. Robust logging enables quicker identification and remediation of security incidents. To mitigate this risk, configure both 'FileAccessAuditLogLevel' and 'FileShareAccessAuditLogLevel' to log successful and failed access attempts. Regularly review audit logs for suspicious activity. Establish a process for analyzing these logs to identify and respond to potential threats promptly.

## Remediation

Manual steps: Amazon FSX File System - Manual remediation steps: To change the file access auditing configuration, Perform the following actions: Sign into the AWS console and Open the Amazon FSx console at https://console.aws.amazon.com/fsx/ Navigate to 'File systems', and choose the Windows file system that is reported Choose the 'Administration' tab On the 'File Access Auditing' panel, choose 'Manage' On the 'Manage file access auditing settings dialog', change the desired settings 5a. For 'Log access to files and folders', select the 'Log successful attempts' and/or 'Log failed attempts' or 5b. For 'Log access to file shares', select the 'Log successful attempts' and/or 'Log failed attempts' For 'Choose an audit event log destination', choose 'CloudWatch Logs' or 'Kinesis Data Firehose'. Then choose an existing log or delivery stream or create a new one Choose 'Save'
