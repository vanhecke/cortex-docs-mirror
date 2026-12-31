# AWS Lightsail Instance allows ingress from the internet
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_LIGHTSAIL_INSTANCE
Clouds: AWS
FID: 60001517
FType: AWS Lightsail Instance allows ingress from the internet
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lightsail-instance-allows-ingress-from-the-internet

## Description

Unrestricted internet ingress to AWS Lightsail instances exposes them to unauthorized access. This misconfiguration leaves instances vulnerable to various attacks. AWS Lightsail instances use a built-in firewall to control inbound traffic. By default, or through misconfiguration, all ports might be open to the internet. This allows attackers to easily scan for open ports and exploit known vulnerabilities, leading to instance compromise and data breaches. Attackers can launch brute-force attacks against common services like SSH, potentially gaining full control. The impact of this misconfiguration includes data exfiltration, unauthorized modification of instance resources, and potential use as a stepping stone for further attacks within the cloud environment. Limiting access to only trusted IP addresses is crucial for minimizing the attack surface and preventing unauthorized access. Implement a least privilege approach. Configure the Lightsail instance's firewall to allow only necessary ports and specific trusted IP addresses. Regularly review and update firewall rules to remove any unnecessary access and mitigate the risk of unauthorized connections. Monitor logs for suspicious activity.

## Remediation

Manual steps: Amazon Lightsail Instance - Manual remediation steps: To restrict the traffic on the AWS Lighsail instance firewall rule to known IP/CIDR range, perform the following actions: Sign in to the Lightsail console https://lightsail.aws.amazon.com/. In the left navigation pane, choose Instances. Choose the reported instance. Choose the Networking tab on your instance's management page. Click on the Edit icon on the rule containing the unrestricted access (0.0.0.0/0 or ::/0) under the Firewall rules section. 6a. Under Source IP addresses, update the IP address or CIDR range field to the Trusted CIDR range. or 6b. Remove the rule which has IP address or CIDR range value as 0.0.0.0/0 or ::/0 by clicking the Delete (trash) icon. Note: Before making any changes, please check the impact on your applications/services.
