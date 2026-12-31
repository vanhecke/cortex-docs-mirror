# OCI Oracle Analytics Cloud (OAC) access is not restricted to allowed sources or deployed within a Virtual Cloud Network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_ANALYTICS_INSTANCE
Clouds: OCI
FID: 60000931
FType: OCI Oracle Analytics Cloud (OAC) access is not restricted to allowed sources or deployed within a Virtual Cloud Network
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-oracle-analytics-cloud-oac-access-is-not-restricted-to-allowed-sources-or-deployed-within

## Description

Oracle Analytics Cloud (OAC) instances accessible from untrusted sources or deployed outside a Virtual Cloud Network (VCN) pose a significant security risk. OAC offers enterprise-grade analytics, but its accessibility from any IP address without proper restrictions increases the attack surface. Unauthorized access could lead to data breaches, data exfiltration, or service disruption. Deploying OAC within a VCN and configuring appropriate network access control lists (ACLs) is crucial to mitigate this risk. Unrestricted OAC access can expose sensitive business data and compromise the integrity of analytical results. Restricting access to authorized sources ensures that only legitimate users can interact with the service, thereby maintaining data confidentiality and preventing unauthorized modifications. Implement network segmentation by deploying all OAC instances within a VCN. Configure network ACLs to allow access only from explicitly trusted IP addresses or subnets. Regularly review and update these rules to maintain the security posture and remove obsolete entries.

## Remediation

Manual steps: OCI Analytics Instance - Manual remediation steps: In Oracle Cloud Infrastructure Console, click Navigation menu icon in the top left corner. Navigate to 'Analytics & AI' and then click on 'Analytics Cloud'. Select the compartment that contains the Oracle Analytics Cloud instance you're looking for. Click the name of the instance you want to control access to. On the Instance Details page under Network Access, click the Edit link next to the Access Control option. Click '+Another Acess Control Rule'. Select the rule 'Type'. Choose 'IP Address' to specify allowed public IP addresses or CIDR blocks, or Service, or choose 'VCN' to allow access from resources within a specific VCN and subnet. Enter the required values for the chosen rule type and click 'Save Changes'.
