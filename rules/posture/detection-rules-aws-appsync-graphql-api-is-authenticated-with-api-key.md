# AWS AppSync GraphQL API is authenticated with API key
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_APPSYNC_GRAPHQL_API
Clouds: AWS
FID: 60000907
FType: AWS AppSync GraphQL API is authenticated with API key
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-appsync-graphql-api-is-authenticated-with-api-key

## Description

AWS AppSync GraphQL APIs using API keys for authentication are vulnerable to unauthorized access. Using API keys allows attackers to easily access the API and potentially compromise sensitive data if the key is exposed. AppSync, a managed GraphQL API service, allows for authentication via API keys. However, API keys are essentially hardcoded credentials within applications. Their compromise grants full access to the API, bypassing intended authorization controls. This creates a significant security risk, as stolen keys enable unauthorized data access and manipulation. A compromised API key results in data breaches, service disruption, and potential regulatory non-compliance. Using alternative authentication methods, such as IAM roles, Cognito User Pools, or OpenID Connect, provides granular control over access, enhancing security posture and minimizing the impact of credential exposure. Implement stronger authentication methods like IAM roles, Cognito User Pools, or OpenID Connect for all AppSync APIs. Regularly rotate API keys if absolutely necessary and employ robust key management practices, including restricting key access and usage only to trusted applications. Monitor API usage for anomalies, which might indicate compromised keys.

## Remediation

Manual steps: AWS Appsync Graphql Api - Manual remediation steps: Note: Changing the API authorization mode from API key to other methods could cause potential disruptions to existing clients or applications relying on API key authentication. It may require updates to client configurations and authentication workflows for your applications. To update the Primary authorization mode option for your AWS AppSync GraphQL API, perform the following actions: Sign in to the AWS Management Console Select the specific region from the region drop-down in the top right corner, for which the alert is generated In the Navigation Panel on the left, Select 'All services' and under 'Front-end Web & Mobile', select 'AWS AppSync' Under the 'APIs' section, select the AppSync API that is reported Navigate to the 'Settings page' from the left panel, Click 'Edit' on the 'Primary authorization mode' section In the 'Primary authorization mode' window, change the 'Authorization mode' from 'API key' to other authentication methods and configure it according to your business requirements Click 'Save' To update the Additional authorization modes for your AWS AppSync GraphQL API, perform the following actions: Sign in to the AWS Management Console Select the specific region from the region drop-down in the top right corner, for which the alert is generated In the Navigation Panel on the left, Select 'All services' and under 'Front-end Web & Mobile', select 'AWS AppSync' Under the 'APIs' section, select the AppSync API that is reported Navigate to the 'Settings page' from the left panel, and click 'Add' in the 'Additional authorization modes' section. In the 'Additional authorization mode' window, select any 'Authorization mode' except 'API key' and configure according to your business requirements, and click 'Add' Navigate to the 'Settings page' from the left panel, select the 'API key' in the 'Authorization mode' column from the 'Additional authorization modes' section, and click 'Delete' to remove the API key authorization mode
