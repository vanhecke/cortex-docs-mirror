# AWS Security Group allows all ingress traffic on CIFS port (445)
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_SECURITY_GROUP
Clouds: AWS
FID: 60001481
FType: AWS Security Group allows all ingress traffic on CIFS port (445)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-security-group-allows-all-ingress-traffic-on-cifs-port-445

## Description

AWS Security Groups permitting unrestricted inbound traffic on port 445, used by the Common Internet File System (CIFS) protocol, pose a significant security risk. This misconfiguration exposes network shares to unauthorized access from any source. CIFS facilitates file sharing across a network. Openly exposing port 445 without restrictions allows attackers to easily access shared files and potentially compromise sensitive data. Untrusted IP addresses can connect to the CIFS share, enabling data exfiltration, malware propagation, or even system control. The impact of this misconfiguration is substantial; unauthorized access could lead to data breaches, ransomware attacks, and significant operational disruption. Restricting access to only trusted networks minimizes the attack surface and protects sensitive data. Following this best practice reduces the likelihood of exploitation and strengthens overall network security. Mitigation involves configuring AWS Security Groups to restrict inbound traffic on port 445 to only trusted IP addresses or networks. Employ least privilege principles; only allow necessary connections, using specific IP addresses or CIDR blocks instead of broadly allowing all traffic. Regularly review and update Security Group rules to maintain a secure configuration.

## Remediation

Manual steps: EC2 Security Group - Manual remediation steps: To restrict the traffic on the security group to known IP/CIDR range, perform the following actions: Log in to the AWS Console Navigate to the 'VPC' service On the left-hand panel, click on 'Security Groups' under the 'Security' section Select the 'Security Group' that is reported. Click on the 'Edit Inbound Rule'. in the 'Edit inbound rules' window, remove or restric the CIDR to trusted IP on the rule which has 'Source' value as 0.0.0.0/0 or ::/0 and 'Port Range' value as 445 (or range containing 445) Click 'Save rules' to save. Note: Before making any changes, please check the impact on your applications/services.
