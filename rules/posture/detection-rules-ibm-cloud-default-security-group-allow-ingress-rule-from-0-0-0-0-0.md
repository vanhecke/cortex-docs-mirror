# IBM Cloud Default Security Group allow ingress rule from 0.0.0.0/0
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_NETWORKING_SECURITY_GROUP; IBM_NETWORKING_VPC
Clouds: IBM_CLOUD
FID: 60000740
FType: IBM Cloud Default Security Group allow ingress rule from 0.0.0.0/0
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-default-security-group-allow-ingress-rule-from-0-0-0-0-0

## Description

Every IBM Cloud VPC is created with a default security group that is applied to network interfaces when no other group is specified. Its inbound rules name a remote, which may be a CIDR block or another security group. A remote of 0.0.0.0/0 matches the whole internet, while a remote naming the group itself allows unrestricted traffic between every member of that group. This policy identifies the default security group of a VPC that has an inbound rule whose remote is either 0.0.0.0/0 or the group itself. The check matches security groups against the default security group recorded on each VPC and then inspects the remote and direction on every rule. An inbound rule open to the internet exposes whatever workload inherits the default group, and because that inheritance is implicit a resource can become reachable without anyone deciding to publish it. A self-referencing remote is subtler but still consequential: it permits unrestricted lateral traffic between all members, so compromising any one workload grants network access to the rest on every port, removing the segmentation that limits how far an intrusion spreads. As a remediation, remove the permissive inbound rule from the default security group, keeping that group as restrictive as possible. Define purpose-built security groups for workloads that require inbound access, scoping each rule to the specific source and port the application needs.

## Remediation

Manual steps: IBM Networking Security Group, IBM Networking VPC - Manual remediation steps: Before making any changes, please check the impact to your applications/services. If the Security Groups reported indeed need to restrict all traffic, follow the instructions below: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Security Groups' Select the 'Security Groups' reported in the alert Go to 'Inbound rules' under 'Rules' tab Click on three dots on the right corner of a row containing rule that has 'Source type' as 'Any' or 'Source' as Security Groups name Click on 'Delete'
