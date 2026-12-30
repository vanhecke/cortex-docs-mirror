# AWS Security Group allows all traffic on RDP port (3389) misconfiguration detected in code

ID: appsec/appsec_aws_25
Severity: Low
Tags: cortex-cloud, appsec

This policy identifies Security groups that allow all traffic on RDP port 3389. Doing so, may allow a bad actor to brute force their way into the system and potentially get access to the entire network. Review your list of security group rules to ensure that your resources are not exposed. As a best practice, restrict RDP solely to known static IP addresses. Limit the access list to include known hosts, services, or specific employees only.

## Response

Resource: AWS::EC2::SecurityGroup Arguments: Properties.SecurityGroupIngress Type: AWS::EC2::SecurityGroup Properties: ... SecurityGroupIngress: - Description: SSH Ingress IpProtocol: tcp FromPort: 3389 ToPort: 3389 - CidrIp: "0.0.0.0/0" + CidrIp: "10.10.10.0/24"
