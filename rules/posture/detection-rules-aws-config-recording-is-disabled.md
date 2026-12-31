# AWS Config Recording is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CONFIG_SERVICE_CONFIGURATION_RECORDER
Clouds: AWS
FID: 60000119
FType: AWS Config Recording is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-config-recording-is-disabled

## Description

AWS Config is a web service that performs configuration management of supported AWS resources within your account and delivers log files to you. AWS config uses configuration recorder to detect changes in your resource configurations and capture these changes as configuration items. It continuously monitors and records your AWS resource configurations and allows you to automate the evaluation of recorded configurations against desired configurations. This policy generates alerts when AWS Config recorder is not enabled.

## Remediation

Sign in to the AWS Management Console Select the specific region from the top down, for which the alert is generated Navigate to service 'Config' from the 'Services' dropdown. If AWS Config set up exists, Go to Settings Click on 'Turn On' button under 'Recording is Off' section, provide required information for bucket and role with proper permission If AWS Config set up doesn't exist Click on 'Get Started' For Step 1, Tick the check box for 'Record all resources supported in this region' under section 'Resource types to record' Under section 'Amazon S3 bucket', select bucket with permission to Config services Under section 'AWS Config role', select a role with permission to Config services Click on 'Next' For Step 2, Select required rule and click on 'Next' otherwise click on 'Skip' For Step 3, Review the created 'Settings' and click on 'Confirm'
