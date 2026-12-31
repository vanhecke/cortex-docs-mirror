# AWS API Gateway REST API execution logging disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_API_GATEWAY_REST_API_STAGE
Clouds: AWS
FID: 60000994
FType: AWS API Gateway REST API execution logging disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-api-gateway-rest-api-execution-logging-disabled

## Description

AWS API Gateway REST APIs lacking execution logging pose a significant security risk. Disabling this feature prevents crucial activity tracking within CloudWatch, hindering incident response, security monitoring, and compliance efforts. API Gateway manages RESTful APIs connecting to backend services. Execution logging, when disabled, leaves API activity untracked, creating a blind spot for malicious activity such as unauthorized access or data breaches. Attackers could exploit this lack of visibility to remain undetected. The impact of this misconfiguration is the inability to monitor API usage, identify security threats, and meet compliance requirements. Enabling logging provides a comprehensive audit trail for troubleshooting, security investigations, and demonstrating compliance with various regulations. To mitigate this risk, ensure execution logging is enabled for all API Gateway REST API stages. Regularly review and audit API Gateway configurations to verify logging functionality.

## Remediation

To enable execution logging on API Gateway Rest API, follow the below steps: Sign in to the AWS console. Navigate to the API Gateway dashboard Under the navigation page, select the 'APIs' Select the REST API reported; under the navigation page, select 'Stages' Select a stage and click on 'Edit' under the 'Logs and tracing' section Under the 'Edit logs and tracing' page, select a value other than 'Off' under the 'CloudWatch logs' dropdown. Click on 'Save'. Repeat this process for all the stages of the reported REST API.
