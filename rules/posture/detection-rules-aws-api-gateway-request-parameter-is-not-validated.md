# AWS API gateway request parameter is not validated
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_API_GATEWAY_METHOD
Clouds: AWS
FID: 60000426
FType: AWS API gateway request parameter is not validated
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-api-gateway-request-parameter-is-not-validated

## Description

AWS API Gateway request parameters lacking validation pose a significant security risk. Unvalidated inputs can lead to various attacks, including injection flaws (SQL injection, cross-site scripting), denial-of-service conditions, and data breaches. API Gateway's request validation feature allows defining constraints on request parameters, such as data types, length, and patterns. Failure to implement this crucial setting leaves the backend integration vulnerable to malicious or improperly formatted requests. Attackers could exploit this misconfiguration to manipulate data, bypass authorization mechanisms, or even execute arbitrary code. The impact of this misconfiguration ranges from application errors and performance degradation to complete system compromise. Robust input validation is paramount for ensuring the integrity and security of the API Gateway and its connected backend services. It is essential to prevent unexpected behavior and protect against malicious actors. To mitigate this risk, implement request validation on all API Gateway endpoints. Define appropriate constraints for each parameter, carefully considering allowed data types and lengths. Regularly review and update these validation rules to account for evolving threats and changing application requirements.

## Remediation

Login to AWS management console Navigate to 'API Gateway' service Select the region for which the API gateway is reported. Find the alerted API by the API gateway ID which is the first part of reported resource and click on it Navigate to the reported method Click on the Edit button on the 'Method Request' section. On the 'Edit method request' page, under 'Method request settings', select the required option from the 'Request Validator' dropdown. Click on the 'save' button to save the changes.
