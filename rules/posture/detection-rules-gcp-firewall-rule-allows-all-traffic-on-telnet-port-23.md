# GCP Firewall rule allows all traffic on Telnet port (23)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000054
FType: GCP Firewall rule allows all traffic on Telnet port (23)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-telnet-port-23

## Description

Unrestricted inbound Telnet (port 23) access on GCP firewall rules poses a significant security risk. Telnet transmits data in plain text, making it highly vulnerable to eavesdropping and man-in-the-middle attacks. This exposes sensitive information, including credentials and commands, to unauthorized access. The GCP firewall service manages network traffic to and from VMs. A misconfiguration allowing all inbound traffic on Telnet port 23 exposes all instances associated with that firewall rule. Attackers could exploit this to gain unauthorized access, potentially leading to data breaches, system compromises, and lateral movement within the cloud environment. The impact of this misconfiguration includes data breaches, service disruptions, and significant financial losses. Restricting access to this port to only trusted IP addresses significantly reduces the attack surface. This best practice minimizes the risk of unauthorized access and protects sensitive information. To mitigate this risk, implement firewall rules that only allow Telnet access from explicitly defined, trusted IP addresses. Regularly review and update firewall rules to ensure only necessary access is permitted. Consider disabling Telnet altogether and using more secure alternatives like SSH, which encrypts communication.

## Remediation

Manual steps: Google VPC Firewall Rule - Manual remediation steps: If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
