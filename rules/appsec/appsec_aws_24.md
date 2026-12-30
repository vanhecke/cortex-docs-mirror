# AWS Security Group allows all traffic on SSH port (22) misconfiguration detected in code

ID: appsec/appsec_aws_24
Severity: Low
Tags: cortex-cloud, appsec

Security groups are stateful and provide filtering of ingress/egress network traffic to AWS resources. We recommend that security groups do not allow unrestricted ingress access to port 22. Removing unfettered connectivity to remote console services, such as SSH, reduces a server's exposure to risk.

## Response

Resource: AWS::EC2::SecurityGroup Arguments: Properties.SecurityGroupIngress Type: AWS::EC2::SecurityGroup Properties: ... SecurityGroupIngress: - Description: SSH Ingress IpProtocol: tcp FromPort: 22 ToPort: 22 - CidrIp: "0.0.0.0/0" + CidrIp: "10.10.10.0/24"
