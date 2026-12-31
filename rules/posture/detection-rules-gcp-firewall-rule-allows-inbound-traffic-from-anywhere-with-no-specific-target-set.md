# GCP Firewall rule allows inbound traffic from anywhere with no specific target set
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000289
FType: GCP Firewall rule allows inbound traffic from anywhere with no specific target set
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-inbound-traffic-from-anywhere-with-no-specific-target-set

## Description

GCP firewall rules permitting inbound traffic from any source without specifying a target represent a significant security misconfiguration. These rules, by default, apply to all instances within the network. The affected service is the GCP firewall, specifically the rules governing inbound traffic. Lack of target filtering creates a broad attack surface, enabling unauthorized access attempts from any IP address. Successful exploitation could lead to complete network compromise and data breaches. Such misconfigurations expose the entire network to attacks. Untrusted IPs can easily access all instances, leading to data exfiltration, system compromise, and significant operational disruption. Restricting inbound traffic to only trusted sources is crucial for minimizing risk. Implement granular firewall rules specifying the exact source IPs and target instances or tags. Regularly review and update firewall rules, removing unnecessary or overly permissive entries. Employ least privilege principles, allowing only necessary inbound traffic.

## Remediation

Manual steps: Google VPC Firewall Rule - Manual remediation steps: Follow the instructions below to restrict the default target parameter (all instances in the network): Login to GCP Console. Go to VPC Network. Go to the Firewall rules. Click on each Firewall rule reported. Click Edit. Change the Targets field from 'All instances in the network' to 'Specified target tags' or 'Specified service account'. Type the target tag/target service account into the Target tags/Target service account field respectively. Review Source IP ranges and change to specific IP ranges if traffic is not required to be allowed from anywhere. Click Save. Reference: https://cloud.google.com/vpc/docs/add-remove-network-tags
