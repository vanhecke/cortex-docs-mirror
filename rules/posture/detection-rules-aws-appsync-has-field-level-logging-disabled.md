# AWS AppSync has field-level logging disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_APPSYNC_GRAPHQL_API
Clouds: AWS
FID: 60000735
FType: AWS AppSync has field-level logging disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-appsync-has-field-level-logging-disabled

## Description

AWS AppSync APIs lacking field-level logging ('ERROR' or 'ALL') present a significant security risk. This misconfiguration hinders comprehensive monitoring and debugging, potentially leaving critical API activity undetected. AWS AppSync's field-level logging enhances security by recording detailed information about data accessed through specific fields within GraphQL APIs. Disabling this feature limits visibility into API interactions, hindering the detection of malicious activities such as data exfiltration or unauthorized access. Attackers could exploit this lack of logging to evade detection. The impact of this misconfiguration includes compromised security monitoring, reduced ability to identify and respond to security incidents, and difficulty in meeting compliance requirements. Enabling field-level logging provides granular insights into API usage, enabling faster detection of suspicious activity and aiding in forensic analysis following security incidents. Mitigate this risk by explicitly enabling field-level logging in your AWS AppSync GraphQL APIs, selecting either 'ERROR' or 'ALL' logging levels. Regularly review and audit your AppSync API configurations to ensure this setting remains enabled and effective. Implement robust monitoring and alerting to detect any unexpected changes or disabling of this critical security feature.

## Remediation

Manual steps: AWS Appsync Graphql Api - Manual remediation steps: To turn on field-level logging on an AWS AppSync GraphQL API, Sign in to the AWS Management Console. In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated In the navigation pane, choose 'AWS AppSync' under the 'Front-end Web & Mobile' section. On the APIs page, choose the name of a reported GraphQL API. On your API's homepage, in the navigation pane, choose Settings. Under API configurations, Click on Edit button. In Edit API configuration window, Under Logging turn on Enable Logging. Under Field resolver log level, choose your preferred field-level logging level Error or All according to your business requirements. Under Create or use an existing role, choose New role to create a new AWS Identity and Access Management (IAM) that allows AWS AppSync to write logs to CloudWatch. Or, choose the Existing role to select the Amazon Resource Name (ARN) of an existing IAM role in your AWS account. Choose Save.
