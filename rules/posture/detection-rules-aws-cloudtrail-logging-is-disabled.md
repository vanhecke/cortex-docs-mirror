# AWS CloudTrail logging is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDTRAIL_TRAIL
Clouds: AWS
FID: 60000409
FType: AWS CloudTrail logging is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudtrail-logging-is-disabled

## Description

AWS CloudTrail logging being disabled presents a significant security risk, hindering the ability to track and audit account activity. This lack of logging makes identifying unauthorized access, data breaches, or malicious insider activity extremely difficult. CloudTrail logs API calls and other account activity, providing a comprehensive audit trail. Disabling logging eliminates this crucial security control, leaving the environment vulnerable to undetected attacks and misconfigurations. Attackers could compromise resources, exfiltrate data, or perform other malicious actions without leaving a trace. The impact of this misconfiguration includes a complete lack of visibility into account activity, making incident response significantly more challenging and potentially leading to regulatory non-compliance. Maintaining comprehensive CloudTrail logs is essential for security monitoring, incident investigation, and regulatory auditing. To mitigate this risk, ensure CloudTrail logging is enabled in all AWS regions. Regularly review CloudTrail logs for suspicious activity. Implement monitoring to detect when CloudTrail logging is unexpectedly disabled, triggering alerts for immediate remediation.

## Remediation

Sign in to AWS Console Navigate to CloudTrail dashboard Click on 'Trails' (Left panel) Click on reported CloudTrail Enable 'Logging' by hovering logging button to 'ON' OR If CLoudTrail is not required you can delete by clicking on the delete icon below the logging hover button.
