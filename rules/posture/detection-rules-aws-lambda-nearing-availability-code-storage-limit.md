# AWS Lambda nearing availability code storage limit
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: LAMBDA_REGION_SUMMARY
Clouds: AWS
FID: 60000181
FType: AWS Lambda nearing availability code storage limit
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lambda-nearing-availability-code-storage-limit

## Description

AWS Lambda functions approaching their code storage limit pose a significant risk of service disruption. Near-capacity conditions can lead to function deployment failures, impacting application availability and functionality. AWS Lambda provides a default code storage limit per region. Exceeding this limit prevents deploying new function versions or updating existing ones. This misconfiguration exposes applications to outages and hinders operational agility. Untrusted actors could exploit this limitation to cause denial-of-service attacks by filling the available storage. The impact of exceeding the Lambda code storage limit includes application downtime and potential business disruption. Maintaining sufficient storage capacity ensures smooth application operation and prevents unexpected service interruptions. Proactive management prevents operational disruptions and associated financial losses. To mitigate this risk, regularly review Lambda function code size and remove or optimize unused functions. Implement automated monitoring and alerting to detect nearing capacity conditions. Consider using techniques like code splitting or function refactoring to reduce individual function sizes. Request a storage limit increase from AWS if necessary, to accommodate growth.

## Remediation

Manual steps: Lambda Region Summary - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to the AWS Lambda Dashboard Click on 'Functions', choose each the lambda function Either remove the function that you no longer use or deduce the code size of the function that if you do not want to remove.
