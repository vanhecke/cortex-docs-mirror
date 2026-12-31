# OCI File Storage File System Export is publicly accessible
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_FILE_STORAGE_FILE_SYSTEM
Clouds: OCI
FID: 60000476
FType: OCI File Storage File System Export is publicly accessible
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-file-storage-file-system-export-is-publicly-accessible

## Description

Publicly accessible Oracle Cloud Infrastructure (OCI) File Storage File System exports pose a significant security risk, enabling unauthorized access to sensitive data. OCI File Storage offers file system exports, allowing network access to file systems. A misconfiguration exposes these exports publicly, bypassing authentication and authorization. Attackers could easily access and exfiltrate sensitive data stored within these file systems, leading to data breaches and regulatory violations. The impact of this misconfiguration includes data loss, unauthorized data access, and reputational damage. Maintaining the privacy and integrity of data requires restricting access to authorized users and systems only. Best practices necessitate strong access controls to prevent unauthorized access. To mitigate this risk, ensure all OCI File Storage File System exports are configured with appropriate network security lists (NSLs) and only allow access from trusted IP addresses. Regularly review and audit export configurations to identify and remediate any misconfigurations. Employ least privilege principles to restrict access to only necessary users and systems.

## Remediation

Manual steps: OCI File Storage File System - Manual remediation steps: Log in to the OCI Console. In the global search bar at the top of the page, enter the name of the File System from the alert and click on it in the results. On the File System's details page, in the 'Resources' menu on the left, click 'Exports'. In the list of exports, click on the export path identified in the alert. Click on 'Edit options' under 'NFS client Export options' In the 'Edit Options' dialog, modify values to restrict access (e.g., specify allowed source CIDRs, enable access only from trusted networks, only read permission etc). Click 'Update'.
