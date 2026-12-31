# AWS CloudTrail log validation is not enabled in all regions
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDTRAIL_TRAIL
Clouds: AWS
FID: 60000004
FType: AWS CloudTrail log validation is not enabled in all regions
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudtrail-log-validation-is-not-enabled-in-all-regions

## Description

AWS CloudTrail log validation ensures data integrity by digitally signing log files, preventing unauthorized modification. Without this, CloudTrail logs may be altered without detection, compromising audit trails and hindering incident response. CloudTrail log file validation leverages digital signatures to create a digest file for each log file written to S3. Disabling this feature exposes organizations to data tampering, making it difficult to ascertain the authenticity of audit logs. Attackers could modify logs to cover their tracks, hindering security investigations and potentially leading to undetected breaches. Compromised log integrity undermines the reliability of security monitoring and forensics. Data breaches might go unnoticed, compliance audits may fail, and investigations may be hampered due to unreliable audit information. Enabling log validation ensures data integrity and strengthens the security posture. Enable CloudTrail log file validation in all regions where CloudTrail is deployed. Regularly review CloudTrail configurations and ensure that log validation remains enabled.

## Remediation

Manual steps: CloudTrail Trail - Manual remediation steps: Sign in to the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Access the 'CloudTrail' service. For each trail reported, under Configuration > Storage Location, make sure 'Enable log file validation' is set to 'Yes'.
