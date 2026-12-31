# IBM Cloud Default Security Group allow all traffic on SSH port (22)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_NETWORKING_SECURITY_GROUP; IBM_NETWORKING_VPC
Clouds: IBM_CLOUD
FID: 60000759
FType: IBM Cloud Default Security Group allow all traffic on SSH port (22)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-default-security-group-allow-all-traffic-on-ssh-port-22

## Description

Every IBM Cloud VPC is created with a default security group that is automatically applied to network interfaces when no other group is specified. A security group is a stateful firewall attached to the interface, and its inbound rules name a remote, a protocol and a port range. A remote of 0.0.0.0/0 matches every address on the internet. This policy identifies the default security group of a VPC where an inbound rule allows traffic from any source to the Secure Shell port 22. The check matches security groups against the default security group recorded on each VPC, then inspects their inbound rules for one that permits all protocols or TCP traffic covering port 22. The default group carries elevated risk because workloads inherit it silently. A resource deployed without an explicit security group is placed behind these rules without any deliberate decision, so an overly permissive default quietly exposes SSH on machines nobody intended to publish. Internet-facing SSH attracts continuous scanning and brute force attempts, and a successful login yields an interactive shell from which an attacker can harvest credentials and move laterally. As a remediation, remove the permissive inbound rule from the default security group and restrict SSH to specific administrative CIDR ranges, or require access through a VPN or bastion host. Keep the default group minimal and attach purpose-built security groups to workloads that need inbound access.

## Remediation

Manual steps: IBM Networking Security Group, IBM Networking VPC - Manual remediation steps: Before making any changes, please check the impact to your applications/services. If the Security Groups reported indeed need to restrict all traffic, follow the instructions below: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Security Groups' Select the 'Security Groups' reported in the alert Go to 'Inbound rules' under 'Rules' tab Click on three dots on the right corner of a row containing rule that has 'Source type' as 'Any' and 'Value' as 22 (or range containing 22) Click on 'Delete'
