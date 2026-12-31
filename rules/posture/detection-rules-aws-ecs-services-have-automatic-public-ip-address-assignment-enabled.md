# AWS ECS services have automatic public IP address assignment enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ECS_SERVICE
Clouds: AWS
FID: 60000816
FType: AWS ECS services have automatic public IP address assignment enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecs-services-have-automatic-public-ip-address-assignment-enabled

## Description

Amazon ECS services with automatic public IP assignment enabled expose services to the internet, increasing the risk of unauthorized access and attacks. This misconfiguration allows attackers to directly access the service without traversing any security controls. The Amazon ECS service's setting for automatic public IP assignment controls whether launched tasks receive public IP addresses. Disabling this feature prevents unintended internet exposure of ECS tasks. Failing to disable automatic public IP assignment exposes services to various threats including unauthorized access, data breaches, and denial-of-service attacks from untrusted IPs. The impact of this misconfiguration is significant; it exposes sensitive data and applications to the internet, leading to potential data breaches, service disruptions, and reputational damage. Restricting public IP assignments to only necessary services enhances the security posture and minimizes the attack surface. To mitigate this risk, disable automatic public IP assignment for all non-publicly facing ECS services. Regularly review and audit ECS configurations to ensure adherence to the least privilege principle. Only enable public IP assignment for services explicitly requiring external access, and employ robust security measures like network segmentation and web application firewalls.

## Remediation

Manual steps: ECS Service - Manual remediation steps: To modify a disable auto-assign public IP for an ECS Service: Use the AWS CLI console or AWS API, as you cannot update network configurations for an ECS Service using the AWS Management Console. Run update-service command in AWS CLI to disable auto-assign public IP for an ECS Service aws ecs update-service --cluster <ECS Cluster Name> --service <ECS Service Name> --network-configuration "awsvpcConfiguration={subnets=[string, string],securityGroups=[string, string],assignPublicIp=DISABLED}" Please Refer to the below URL: https://docs.aws.amazon.com/cli/latest/reference/ecs/update-service.html
