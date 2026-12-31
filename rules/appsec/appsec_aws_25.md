# AWS Security Group allows all traffic on RDP port (3389) misconfiguration detected in code
RuleID: APPSEC_AWS_25
Sev: LOW
Cat: Public Exposure
Subcat: Sensitive Ports
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 0351493c-9989-4b33-ad86-18dbe406e710
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-25

## Impact

This policy identifies Security groups that allow all traffic on RDP port 3389. Doing so, may allow a bad actor to brute force their way into the system and potentially get access to the entire network. Review your list of security group rules to ensure that your resources are not exposed. As a best practice, restrict RDP solely to known static IP addresses. Limit the access list to include known hosts, services, or specific employees only.

## How to Fix

Resource: AWS::EC2::SecurityGroup Arguments: Properties.SecurityGroupIngress Type: AWS::EC2::SecurityGroup Properties: ... SecurityGroupIngress: - Description: SSH Ingress IpProtocol: tcp FromPort: 3389 ToPort: 3389 - CidrIp: "0.0.0.0/0" + CidrIp: "10.10.10.0/24"
