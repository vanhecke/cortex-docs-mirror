# AWS Opensearch domain Error logging disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000924
FType: AWS Opensearch domain Error logging disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-opensearch-domain-error-logging-disabled

## Description

AWS Opensearch domains lacking error logging configuration pose a significant security risk. This misconfiguration hinders effective troubleshooting, security auditing, and incident response. Opensearch error logs provide crucial information about service operation issues, including warnings and errors. Disabling these logs prevents detection of potential attacks or misconfigurations, such as unauthorized access attempts or data breaches. Without error logs, identifying the root cause of problems and mitigating security threats becomes significantly more challenging. The impact of this misconfiguration includes delayed incident response, difficulty in security assessments, and increased vulnerability to exploitation. Comprehensive logging is crucial for maintaining the security and operational integrity of Opensearch domains. Enabled error logging facilitates proactive threat detection and streamlined troubleshooting. To mitigate this risk, ensure error logging is enabled for all AWS Opensearch domains. Regularly review and monitor these logs for suspicious activity.

## Remediation

To enable the AWS Opensearch domain with error logs: Sign into the AWS console and navigate to the Opensearch Service Dashboard In the navigation pane, under 'Managed Clusters', select 'Domains' Choose the reported Elasticsearch domain On the Logs tab, select 'Error logs' and choose 'Enable'. In the 'Set up error logs' section, in the 'Select log group from CloudWatch logs' setting, Create/Use existing CloudWatch Logs log group as per your requirement In 'Specify CloudWatch access policy', create new/Select an existing policy as per your requirement Click on 'Enable'
