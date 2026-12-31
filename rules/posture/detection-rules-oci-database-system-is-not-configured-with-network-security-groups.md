# OCI Database system is not configured with Network Security Groups
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_ORACLEDATABASE_BMVM_DBSYSTEM
Clouds: OCI
FID: 60000942
FType: OCI Database system is not configured with Network Security Groups
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-database-system-is-not-configured-with-network-security-groups

## Description

OCI Database systems lacking Network Security Groups (NSGs) are vulnerable to unauthorized access. This misconfiguration exposes databases to attacks from untrusted IPs. Oracle Cloud Infrastructure (OCI) Database Systems rely on NSGs for controlling network traffic. Without NSGs, inbound and outbound connections are not properly restricted, increasing the risk of data breaches and unauthorized database modifications. Attackers could exploit this to gain access to sensitive data. The impact of this misconfiguration is significant, potentially leading to data exfiltration, unauthorized database changes, and service disruptions. Implementing NSGs provides granular control over network access, ensuring only authorized connections can reach the database system. This mitigates the risk of various attacks and strengthens overall database security. To remediate this, configure NSGs on all OCI Database systems. Define rules within the NSG to allow only necessary inbound and outbound traffic based on IP addresses, ports, and protocols. Regularly review and update these rules to maintain optimal security posture and remove any outdated or unnecessary access permissions.

## Remediation

Note: A restrictive Network Security Group (NSG) must be created before applying it to a DB System. Ensure the NSG's rules permit traffic only on the specific ports required for operation. Sign in to the Oracle Cloud Console. Open the navigation menu and select 'Oracle Database' > 'Oracle Base Database Service' Click on the compartment that contains your DB System. Select the specific DB System you want to update. In the 'Network' details, click the 'Edit' link to the right of the 'Network security groups' field. In the 'Edit network security groups' dialog, click '+ Another network security group' to add an NSG to the DB system. Click 'Save'. Reference: https://docs.oracle.com/en-us/iaas/base-database/doc/manage-network-security-groups-db-system.html
