# IBM Cloud Virtual Private Cloud (VPC) classic access is enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_NETWORKING_VPC
Clouds: IBM_CLOUD
FID: 60000755
FType: IBM Cloud Virtual Private Cloud (VPC) classic access is enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-virtual-private-cloud-vpc-classic-access-is-enabled

## Description

IBM Cloud VPC classic access is a setting fixed at VPC creation that links the VPC to the account's IBM Cloud classic infrastructure, allowing resources on the two networks to route to each other directly. Once enabled it cannot be turned off, and only one VPC per region may hold it. This policy identifies VPCs where classic access is enabled. The check reads the classic_access attribute on each VPC and reports those where it is set to true. Classic access merges two network estates that are otherwise isolated, so the security boundary between them disappears. A workload compromised on either side can route directly to hosts on the other, and the classic infrastructure typically predates the VPC environment and is governed by a different and often weaker set of controls, including separate firewall models and older operating system images. The resulting path bypasses the segmentation the VPC was intended to provide, widening the blast radius of any single intrusion across both environments. As a remediation, confirm whether the classic connectivity is still required. Because the setting is immutable, removing it means migrating workloads to a VPC created without classic access. Where the link must remain, restrict traffic crossing it with security groups and network ACLs so that only the specific hosts and ports that need the connection can use it.

## Remediation

Manual steps: IBM Networking VPC - Manual remediation steps: Refer to https://cloud.ibm.com/docs/vpc?topic=vpc-deleting-vpc-resources&interface=ui to safely delete the affected VPC. Note- A VPC must be set up for classic access when it is created & it cannot be updated to enable or disable classic access.
