# Alibaba Cloud Security group is overly permissive to all traffic

ID: posture/detection-rules-alibaba-cloud-security-group-is-overly-permissive-to-all-traffic
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Overly permissive Alibaba Cloud Security Groups allow unrestricted inbound and outbound traffic, increasing the attack surface and compromising network security. Alibaba Cloud Security Groups act as virtual firewalls controlling network traffic to and from Alibaba Cloud resources like Elastic Compute Service (ECS) instances. A misconfigured Security Group, allowing all traffic ('all','0.0.0.0/0'), exposes these resources to unauthorized access, potentially leading to data breaches, malware infections, and denial-of-service attacks from untrusted IPs. The impact of this misconfiguration includes unauthorized access to sensitive data, system compromise, and significant service disruptions. Restricting access only to necessary traffic minimizes the blast radius of potential attacks, improves security posture, and enhances compliance. Implement least privilege access control by explicitly defining allowed inbound and outbound rules for each Security Group. Regularly review and update these rules to reflect current application needs. Employ principle of least privilege to grant only necessary access to specific IPs and ports. Monitor network traffic for suspicious activity.

## Response

Manual steps: Alibaba ECS Security Group - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range. Click on 'OK'
