# IBM Cloud VPC ACL allow ingress rule from 0.0.0.0/0 to SSH port
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_NETWORKING_NETWORK_ACL
Clouds: IBM_CLOUD
FID: 60000739
FType: IBM Cloud VPC ACL allow ingress rule from 0.0.0.0/0 to SSH port
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-vpc-acl-allow-ingress-rule-from-0-0-0-0-0-to-ssh-port

## Description

An IBM Cloud VPC network ACL is a stateless packet filter applied at the subnet boundary, holding rules that allow or deny traffic by direction, source, destination and protocol. Inbound rules govern traffic entering the subnet. A source of 0.0.0.0/0 matches every address on the internet, and a rule whose protocol is all permits every port, including the Secure Shell port 22. This policy identifies network ACLs containing an inbound allow rule that accepts traffic from any source to the SSH port. A rule qualifies when it permits TCP traffic whose destination port range covers 22, or when it permits all protocols and therefore every port by implication. SSH reachable from the internet is continuously scanned and subjected to credential stuffing and brute force attempts against any account that permits password authentication. Successful entry delivers an interactive shell on the host rather than access to a single application, giving an attacker a position from which to read local credentials, pivot to neighbouring subnets and establish persistence. Because the ACL is evaluated at the subnet boundary, a single permissive rule exposes every workload placed in that subnet rather than one machine. As a remediation, narrow the inbound rule so that SSH is reachable only from specific administrative CIDR ranges, or remove it and provide administrative access through a VPN or bastion host. Where a broad allow-all rule is in place, replace it with explicit rules for the ports the workload genuinely serves.

## Remediation

Manual steps: IBM Networking Network ACL - Manual remediation steps: Before making any changes, please check the impact to your applications/services. If the VPC ACL reported indeed need to restrict all traffic, follow the instructions below: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Access Control Lists' Select the 'Access Control Lists' reported in the alert Under 'Inbound rules' Click on three dots on the right corner of a row containing rule that has a port range value of ALL or a port range that includes port 22 and has a Source of 0.0.0.0/0 Click on 'Delete'
