# GCP Firewall rule allows all traffic on MongoDB port (27017)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000064
FType: GCP Firewall rule allows all traffic on MongoDB port (27017)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-mongodb-port-27017

## Description

Unrestricted inbound traffic on MongoDB port 27017 in GCP firewall rules exposes the database to unauthorized access. This misconfiguration significantly increases the attack surface, allowing attackers to potentially compromise sensitive data. The GCP firewall service manages network traffic filtering for VMs and other resources. A firewall rule permitting all inbound traffic on port 27017 bypasses essential security controls. This exposes the MongoDB database to attacks from any IP address, including malicious actors who could exploit this to steal, modify, or delete data. The impact of this misconfiguration ranges from data breaches and service disruptions to complete system compromise. Restricting access to only trusted IP addresses is crucial for maintaining data integrity and confidentiality. This best practice limits the potential entry points for attackers and reduces the blast radius of a successful breach. To remediate, create new firewall rules that explicitly allow inbound traffic on port 27017 only from specific, trusted IP addresses. Remove or modify the existing rule allowing all inbound traffic on this port. Regularly review and update these rules to reflect changes in network architecture and security requirements. Consider using more granular access controls, such as IP address ranges or dedicated virtual networks.

## Remediation

If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
