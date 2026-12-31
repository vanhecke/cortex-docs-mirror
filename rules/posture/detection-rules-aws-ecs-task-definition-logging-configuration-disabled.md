# AWS ECS task definition logging configuration disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ECS_TASK_DEFINITION
Clouds: AWS
FID: 60000913
FType: AWS ECS task definition logging configuration disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecs-task-definition-logging-configuration-disabled

## Description

AWS ECS task definitions lacking logging configuration present a significant security risk. Disabling logging hinders monitoring and incident response capabilities, making it difficult to detect and respond to malicious activities within containers. Amazon ECS logging captures container logs, providing crucial insights into application behavior and potential security breaches. Without this logging, attackers could exploit misconfigurations or vulnerabilities undetected, potentially leading to data exfiltration, unauthorized access, or denial-of-service attacks. The lack of visibility makes identifying the root cause of security incidents far more challenging. The impact of this misconfiguration includes compromised data integrity, compromised confidentiality, and disrupted service availability. Effective logging allows for prompt identification of suspicious activities, enabling rapid remediation and minimizing the impact of potential breaches. Implementing robust logging is essential for maintaining security posture and compliance requirements. To mitigate this risk, enable logging for all AWS ECS task definitions. Regularly review logs for any suspicious activity and ensure logs are retained for a sufficient period to meet compliance and investigation needs.

## Remediation

To enable log configuration for your Amazon ECS task definitions, follow these steps: Sign into the AWS console and navigate to the Amazon ECS console In the navigation pane, choose 'Task definitions' Choose the task definition to be updated Select 'Create new revision', and then click on 'Create new revision'. On the 'Create new task definition revision' page, select the container with logging configuration disabled Under the 'Logging' section, enable 'Use log collection' Select the log driver to be used under the dropdown At 'awslogs-group', specify the log group that the logdriver sends its log streams to Specify the remaining configuration as per the requirements Choose 'Update'.
