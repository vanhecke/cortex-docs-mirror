# GCP VM disks not encrypted with Customer-Supplied Encryption Keys (CSEK)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_DISK
Clouds: GCP
FID: 60000150
FType: GCP VM disks not encrypted with Customer-Supplied Encryption Keys (CSEK)
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-disks-not-encrypted-with-customer-supplied-encryption-keys-csek

## Description

Compute Engine Virtual Machine disks lacking Customer-Supplied Encryption Keys (CSEKs) represent a significant security risk. Unencrypted disks increase the potential for data breaches if the underlying infrastructure is compromised. Google Compute Engine allows encryption of Virtual Machine disks using CSEKs, providing stronger data protection than default encryption. Failure to utilize CSEKs leaves sensitive data vulnerable to unauthorized access if Google's key management system is compromised or if an attacker gains access to the Virtual Machine. This exposes confidential information to potential theft or misuse. The impact of this misconfiguration includes unauthorized access to sensitive data stored on the Virtual Machine disks, leading to data breaches, regulatory non-compliance, and reputational damage. Using CSEKs ensures that even if Google's infrastructure is compromised, data remains protected as decryption requires access to the customer's keys, which are stored securely outside of Google's environment. To mitigate this risk, encrypt all business-critical Compute Engine Virtual Machine disks with CSEKs. Regularly audit disk encryption settings to ensure compliance and promptly address any unencrypted disks. Implement strong key management practices, including access control and regular key rotation, for CSEKs to further enhance security.

## Remediation

Manual steps: Google Compute Engine Disk - Manual remediation steps: Currently, we cannot update the encryption of an existing disk. So to fix this alert, Create a new VM disk with Encryption set to Customer supplied, migrate all required data from reported VM disk to newly created disk and delete the reported VM disk. To create a new CSEK-encrypted disk: Log in to the Google Cloud Console. Open the Navigation menu and navigate to Compute Engine and Go to Disks. Click Create disk from the top menu bar. Fill in the standard disk parameters as you desire. Scroll down to the Encryption section (you may need to expand Advanced options, depending on your console view). Select Customer-supplied encryption key (CSEK). Choose your key format and provide the key in the text box, e.g. a Wrapped key. Click Create. To delete the reported GCP VM disk: Ensure the reported disk has been detached from any running virtual machines. In the Google Cloud Console, navigate to Compute Engine and go to Disks. Locate the reported disk in the list and check the box next to its name. Click Delete from the top menu bar. Click Delete again in the confirmation dialog box to permanently remove the disk.
