# AWS Auto Scaling group launch configuration has public IP address assignment enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_AUTO_SCALING_LAUNCH_CONFIGURATION
Clouds: AWS
FID: 60000813
FType: AWS Auto Scaling group launch configuration has public IP address assignment enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-auto-scaling-group-launch-configuration-has-public-ip-address-assignment-enabled

## Description

Auto Scaling groups launching EC2 instances with public IP addresses enabled present a significant security risk. Instances are directly exposed to the internet, increasing the attack surface. The AWS Auto Scaling service manages the scaling of EC2 instances. A launch configuration dictates settings for new instances, including public IP assignment. Disabling public IP assignment ensures instances are only accessible through controlled channels like load balancers or VPNs. Failure to follow this best practice exposes instances to unauthorized access, potentially leading to data breaches or system compromises from untrusted IPs. The impact of this misconfiguration is substantial; it allows direct access to EC2 instances, bypassing security controls and increasing the risk of unauthorized access, data exfiltration, and malware infection. Restricting public IP assignment improves security posture and minimizes the attack surface. This is critical for maintaining compliance and protecting sensitive data. To mitigate this, ensure all Auto Scaling group launch configurations are configured to not assign public IP addresses. Utilize load balancers or NAT gateways for external access. Regularly review and audit launch configurations to identify and remediate any instances with public IP addresses enabled.

## Remediation

Manual steps: AWS Auto Scaling Launch Configuration - Manual remediation steps: AWS Launch configurations are a legacy feature. Launch Templates are the modern and recommended way to specify launch parameters for your Auto Scaling groups. To Migrating from a Launch Configuration Open the Amazon EC2 console. In the navigation pane, under Auto Scaling, Select Auto Scaling Groups and choose Launch Configurations. Select the launch configuration you want to replace. Choose Copy to launch template, then select copy selected. Give the new template a name in the Copy to launch template window. Click Copy. On the navigated Launch Templates windows, Select newly created launch template and click Actions and then choose Modify template. Expand the Advanced network configuration under the Network settings. Select Disable for the Auto-assign public IP dropdown for all the network interfaces.
