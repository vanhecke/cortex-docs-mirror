# GCP Firewall rule allows all traffic on Oracle DB port (1521)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000059
FType: GCP Firewall rule allows all traffic on Oracle DB port (1521)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-oracle-db-port-1521

## Description

Unrestricted inbound traffic on TCP port 1521, the default port for Oracle databases, within Google Cloud Platform (GCP) firewalls presents a significant security risk. This misconfiguration exposes the database to unauthorized access from any IP address, increasing the likelihood of data breaches or unauthorized database modifications. GCP firewall rules control network traffic to and from Virtual Machines (VMs). A firewall rule allowing all inbound traffic on port 1521 bypasses crucial access controls. Attackers can exploit this misconfiguration to connect to the database, potentially exfiltrating sensitive data, executing malicious queries, or even gaining control of the underlying VM. This significantly compromises data confidentiality, integrity, and availability. The impact of this misconfiguration could be severe, leading to data loss, financial losses due to unauthorized transactions, regulatory fines for non-compliance, and reputational damage. Restricting access to the database to only trusted IP addresses is crucial for minimizing the attack surface and enhancing security posture. This principle of least privilege ensures only authorized entities can access the database. To mitigate this risk, configure GCP firewall rules to allow inbound traffic on port 1521 only from explicitly trusted IP addresses. Regularly review and update these firewall rules, removing any unnecessary allowances. Implement robust logging and monitoring to detect and respond to any suspicious database activity. Consider using more granular access controls such as database-level permissions to further restrict access.

## Remediation

If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
