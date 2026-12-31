# GCP VPC network not configured with DNS policy with logging enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_NETWORK
Clouds: GCP
FID: 60000670
FType: GCP VPC network not configured with DNS policy with logging enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vpc-network-not-configured-with-dns-policy-with-logging-enabled

## Description

GCP VPC networks lacking a DNS policy with logging enabled pose a significant security risk. This misconfiguration hinders the monitoring of DNS queries within the network, limiting visibility into potential malicious activity. Cloud DNS logging provides crucial insights into DNS requests made by clients within the VPC. Without enabled logging, anomalous domain name requests indicative of data exfiltration or command-and-control communication go undetected. Attackers can leverage this lack of visibility to bypass security controls and compromise systems. The impact of this misconfiguration includes compromised data, system breaches, and potential lateral movement within the network. Enabling DNS logging provides crucial threat detection capabilities, allowing security teams to identify and respond to malicious activity in a timely manner. Proactive monitoring is vital for maintaining network security and integrity. To mitigate this risk, configure a DNS policy for each VPC network and ensure that logging is enabled. Implement a firewall rule to block egress UDP/53 and TCP/443 traffic, forcing all DNS queries through the monitored Cloud DNS service. Regularly review and analyze DNS logs for suspicious activity.

## Remediation

To add DNS server policy with logging to a VPC network, Login to GCP console Navigate to service 'VPC network'(Left Panel) Click on the alerting VPC network Click on 'EDIT' Under 'DNS server policy' dropdown, select an available service policy or 'create a new server policy' as required Link: https://cloud.google.com/dns/docs/policies#creating Click on 'SAVE' To enable logging to a DNS policy that is attached to a VPC follow the below reference, Login to GCP console Navigate to service 'VPC network'(Left Panel) Click on the alerting VPC network Click on the attached 'DNS server policy' Click on 'EDIT POLICY' Under section 'Logs' select 'On' Click on 'SAVE'
