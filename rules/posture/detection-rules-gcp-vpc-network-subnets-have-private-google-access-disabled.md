# GCP VPC Network subnets have Private Google access disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_SUBNET
Clouds: GCP
FID: 60000115
FType: GCP VPC Network subnets have Private Google access disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vpc-network-subnets-have-private-google-access-disabled

## Description

Disabling Private Google Access on Google Cloud Platform (GCP) VPC network subnets exposes virtual machine instances to potential attacks. This misconfiguration allows instances to access Google APIs and services via public internet routes, increasing the attack surface and compromising sensitive data. Private Google Access uses internal IP addresses for communication with Google services, preventing exposure to the public internet. Disabling this feature forces Virtual Machine instances to use public IP addresses, making them vulnerable to unauthorized access and data breaches. Attackers could exploit this to gain unauthorized access to the Virtual Machines or internal Google services. The impact of this misconfiguration is increased risk of data breaches, unauthorized access to sensitive resources, and potential compliance violations. Maintaining Private Google Access ensures that Virtual Machines communicate with Google services securely and privately, minimizing the risk of external threats. This best practice strengthens the security posture and protects against a wide range of attacks. To remediate this, enable Private Google Access on all VPC network subnets. Ensure that all Virtual Machines within these subnets utilize Private Google Access for communication with Google services. Regularly audit network configurations to verify the continued use of Private Google Access and identify any instances where it has been inadvertently disabled.

## Remediation

Manual steps: Google VPC Subnet - Manual remediation steps: Login to GCP Portal Go to VPC network (Left Panel) Select VPC networks Click on the name of a reported subnet, The 'Subnet details' page will be displayed Click on 'EDIT' button Set 'Private Google access' to 'On' Click on 'Save' For more information, refer: https://cloud.google.com/vpc/docs/configure-private-google-access#enabling-pga
