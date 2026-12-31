# AWS API gateway request authorisation is not set
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_API_GATEWAY_METHOD
Clouds: AWS
FID: 60000425
FType: AWS API gateway request authorisation is not set
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-api-gateway-request-authorisation-is-not-set

## Description

AWS API Gateways with missing request authorization pose a significant security risk, allowing unauthorized access to backend systems. These gateways, specifically those using the REST protocol, lack a crucial layer of protection for client requests. Without proper authorization, attackers can potentially manipulate requests, leading to data breaches or service disruption. AWS API Gateway methods handle client requests before forwarding them to backend integrations. Failing to configure request authorization on these methods leaves them vulnerable to various attacks. Malicious actors can directly interact with backend resources without authentication, exploiting potential misconfigurations in the backend systems. A misconfiguration in API Gateway request authorization leaves sensitive data exposed and services vulnerable to unauthorized access and manipulation. Implementing robust authorization ensures only authenticated and authorized users can access backend resources, protecting data integrity and system stability. This is crucial for maintaining compliance and preventing data breaches. To mitigate this, configure appropriate request authorization for all REST API Gateway methods. Utilize authorization types such as AWS_IAM, OAuth 2.0, or custom authorizers depending on the specific security needs. Regularly review and update authorization settings to ensure ongoing protection against evolving threats.

## Remediation

Manual steps: Amazon API Gateway Method - Manual remediation steps: Login to AWS management console Navigate to 'API Gateway' service Select the region for which the API gateway is reported. Find the alerted API by the API gateway ID which is the first part of reported resource and click on it Navigate to the reported method Click on the Edit button on the 'Method Request' section. On the 'Edit method request' page, under 'Method request settings', select 'AWS_IAM' from the 'Authorization' dropdown. Click on the 'save' button to save the changes.
