# AWS Lightsail Instance does not restrict traffic on admin ports
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_LIGHTSAIL_INSTANCE
Clouds: AWS
FID: 60001483
FType: AWS Lightsail Instance does not restrict traffic on admin ports
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lightsail-instance-does-not-restrict-traffic-on-admin-ports

## Description

AWS Lightsail instances with unrestricted access on ports 22 or 3389 are vulnerable to unauthorized access. These ports are commonly used for remote administration, making them prime targets for attackers. The Lightsail firewall controls inbound traffic to instances via their public IP addresses. A misconfiguration allowing unrestricted access ("0.0.0.0/0" or "::/0") to ports 22 (SSH) or 3389 (RDP) exposes the instance to brute-force attacks and unauthorized login attempts from any IP address. Successful compromise grants attackers complete control. Such misconfigurations leave the instance and potentially associated resources vulnerable to data breaches, malware infections, and further lateral movement within the environment. Restricting access to only trusted IP addresses minimizes the attack surface and strengthens security. Mitigate this risk by configuring Lightsail's firewall rules to only allow inbound connections on ports 22 and 3389 from explicitly defined, trusted IP addresses. Regularly review and update these rules, removing any untrusted IP addresses that might have been added accidentally.

## Remediation

Manual steps: Amazon Lightsail Instance - Manual remediation steps: To restrict the traffic on the AWS Lighsail instance firewall rule to known IP/CIDR range, perform the following actions: Sign in to the Lightsail console https://lightsail.aws.amazon.com/. In the left navigation pane, choose Instances. Choose the reported instance. Choose the Networking tab on your instance's management page. Click on the Edit icon on the rule contains the unrestricted access ("0.0.0.0/0" or "::/0") on port 22 or 3389 under the 'IPv4 Firewall' section or 'IPv6 firewall' 6a. Click on 'Restrict to IP address' to update Source IP address to the Trusted CIDR range or 6b. Remove the rule which has 'Source' value as 0.0.0.0/0 or ::/0 and 'Port Range' value as 22 or 3389 or (range containing 3389 or 22) by clicking delete icon. Note: Before making any changes, please check the impact on your applications/services.
