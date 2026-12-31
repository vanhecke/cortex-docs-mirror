# OCI File Storage File Systems are not encrypted with a Customer Managed Key (CMK)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_FILE_STORAGE_FILE_SYSTEM
Clouds: OCI
FID: 60000477
FType: OCI File Storage File Systems are not encrypted with a Customer Managed Key (CMK)
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-file-storage-file-systems-are-not-encrypted-with-a-customer-managed-key-cmk

## Description

Oracle Cloud Infrastructure (OCI) File Storage file systems lacking Customer Managed Key (CMK) encryption could have risk of sensitive data being accessed or compromised by unauthorized. Data stored within unencrypted file systems is vulnerable to unauthorized access if the underlying storage is compromised. OCI File Storage offers encryption using both Customer Managed Keys (CMKs) and service-managed keys. However, relying solely on service-managed keys leaves the encryption key lifecycle under the control of the cloud provider, increasing the risk of data exposure in case of a provider-side compromise. Attackers gaining access to the storage infrastructure could directly read sensitive data. The impact of this misconfiguration could lead to data breaches, regulatory non-compliance, and reputational damage. Using CMKs provides stronger data protection by ensuring the customer maintains complete control over the encryption key lifecycle, significantly reducing the risk of unauthorized data access. To mitigate this risk, encrypt all OCI File Storage file systems with CMKs. Establish a robust key management process, including key rotation and access control policies, to maintain the integrity and confidentiality of your data. Regularly audit your file system configurations to verify encryption is correctly applied and managed.

## Remediation

Manual steps: OCI File Storage File System - Manual remediation steps: Login to the OCI Console. In the top-left navigation menu, go to 'Storage' > 'File Storage' > 'File Systems'. Locate and click the File System reported in the alert. In the File System details page, find the 'Encryption' section. Click 'Edit' next to the current 'Encryption key: Oracle-managed key' and select 'Encrypt using customer-managed keys'. Select the desired Vault from the appropriate compartment. Select the Customer Managed Key (CMK) you wish to use. Click 'Save changes'.
