# OCI File Storage File System access is not restricted to root users
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_FILE_STORAGE_EXPORT
Clouds: OCI
FID: 60000484
FType: OCI File Storage File System access is not restricted to root users
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-file-storage-file-system-access-is-not-restricted-to-root-users

## Description

Unrestricted access to Oracle Cloud Infrastructure (OCI) File Storage File Systems by root users presents a significant security risk. Root users possessing excessive privileges can potentially compromise sensitive data and disrupt operations. OCI File Storage File Systems offer granular access control mechanisms. However, if these settings are not properly configured, root users may enjoy unrestricted access, enabling them to read, write, delete, or modify any file within the system. This misconfiguration exposes the entire File System to unauthorized actions, potentially leading to data breaches, ransomware attacks, or service disruption. The impact of this misconfiguration could be severe, ranging from data loss and corruption to complete system compromise. Maintaining restricted access for root users is crucial to uphold data integrity, confidentiality, and system availability. Limiting root access reduces the potential blast radius of a compromised account. To mitigate this risk, enforce strict access control policies for OCI File Storage File Systems. Regularly review and audit user permissions, ensuring that only authorized users with necessary privileges can access specific file systems. Implement least privilege principles, granting only the minimum necessary access rights to each user or group. Furthermore, monitor access logs for suspicious activities.

## Remediation

Log in to the OCI Console. In the global search bar at the top of the page, enter the name of the File System from the alert and click on it in the results. On the File System's details page, in the 'Resources' menu on the left, click 'Exports'. In the list of exports, click on the export path identified in the alert. Click on 'Edit options' under 'NFS client Export options' In the 'Edit Options' dialog, change the 'Squash' value for that entry to 'ROOT' and ensure that 'Squash UID' and 'Squash GID' are set to 65534. Click 'Update'.
