# AWS Security Group allows all traffic on RDP port (3389)

ID: posture/detection-rules-aws-security-group-allows-all-traffic-on-rdp-port-3389
Severity: Low
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Security groups permitting unrestricted inbound traffic on RDP port 3389 pose a significant risk of unauthorized access. This misconfiguration exposes Virtual Machines to brute-force attacks and potential network compromises. The RDP service, port 3389, provides remote desktop access to Virtual Machines. Allowing all inbound traffic on this port bypasses essential security controls. Attackers can easily exploit this weakness by using automated tools to guess passwords, potentially gaining control of the Virtual Machine and subsequently the entire network. A successful compromise could lead to data breaches, malware infections, and complete system takeover. Restricting RDP access to only trusted sources mitigates this risk, ensuring that only authorized users can connect. This best practice minimizes the attack surface and strengthens overall network security. To remediate this misconfiguration, restrict inbound RDP access to only specific IP addresses or ranges using security group rules. Implement multi-factor authentication (MFA) for all RDP connections. Regularly review and update security group rules to ensure they align with current security needs and remove any outdated or unnecessary rules.

## Response

Manual steps: EC2 Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. If the Security Group reported indeed need to restrict all traffic, follow the instructions below: Log in to the AWS Console Navigate to the 'VPC' service Select the 'Security Group' reported in the alert Click on the 'Inbound Rule' Remove the rule which has 'Source' value as 0.0.0.0/0 or ::/0 and 'Port Range' value as 3389 (or range containing 3389)
