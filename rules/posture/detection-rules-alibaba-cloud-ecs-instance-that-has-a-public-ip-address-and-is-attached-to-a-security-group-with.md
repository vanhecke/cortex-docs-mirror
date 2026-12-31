# Alibaba Cloud ECS instance that has a public IP address and is attached to a security group with internet access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_INSTANCE
Clouds: ALIBABA_CLOUD
FID: 60000342
FType: Alibaba Cloud ECS instance that has a public IP address and is attached to a security group with internet access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ecs-instance-that-has-a-public-ip-address-and-is-attached-to-a-security-group-with

## Description

Publicly accessible Alibaba Cloud Elastic Compute Service (ECS) instances represent a significant security risk. These instances, when associated with security groups allowing unrestricted internet access, are vulnerable to unauthorized access and compromise. The ECS service allows assigning public IP addresses to instances, and security groups control network access. However, default configurations often grant excessive permissions, such as 'allow all inbound traffic', exposing the instance to various attacks, including port scanning, brute-force login attempts, and malware infections. Untrusted IP addresses can easily connect and exploit any open ports. A misconfiguration of this nature could lead to data breaches, system compromise, and significant financial losses. Restricting internet access to only essential ports and IP addresses is crucial for minimizing the attack surface and enhancing the security posture. This best practice reduces the likelihood of successful exploits and limits the impact of any potential compromise. To mitigate this risk, ensure that ECS instances with public IP addresses are only attached to security groups with strictly defined inbound rules. Limit inbound traffic to necessary ports and only allow connections from trusted IP addresses. Regularly review and update security group rules, removing any unnecessary permissions. Implement robust monitoring to detect and respond promptly to unauthorized access attempts.

## Remediation

To restrict ECS instance public exposure, modify Security Groups rules allowing all traffic. To restrict Security Groups allowing all traffic, follow the instructions below: Log in to Alibaba Cloud Portal Go to Elastic Compute Service Click on the reported ECS instance In the left-side navigation pane, choose Security Groups Check the rules of each security group by clicking on 'Add Rules' in the Actions column In Inbound tab, Select the rule having 'Action' as Allow and 'Authorization Object' as 0.0.0.0/0, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range. Click on 'OK'
