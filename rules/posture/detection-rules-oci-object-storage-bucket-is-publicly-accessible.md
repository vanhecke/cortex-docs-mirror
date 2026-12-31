# OCI Object Storage bucket is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_OBJECT_STORAGE_BUCKET
Clouds: OCI
FID: 60000472
FType: OCI Object Storage bucket is publicly accessible
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-object-storage-bucket-is-publicly-accessible

## Description

Publicly accessible Object Storage buckets in OCI pose a significant security risk, enabling unauthorized access to sensitive data. This misconfiguration allows anyone with knowledge of the bucket's name to access its contents, regardless of authentication or authorization. Object Storage buckets are configured with access control lists (ACLs) determining who can access them. A publicly accessible bucket lacks appropriate restrictions, effectively granting open access to its data. This allows attackers to easily download sensitive information, potentially leading to data breaches, regulatory fines, and reputational damage. Compromise could occur via data exfiltration or malicious file uploads. The impact of this misconfiguration is substantial. Sensitive data exposure can result in financial losses, legal repercussions, and erosion of customer trust. Restricting public access to Object Storage buckets is crucial for maintaining data confidentiality and integrity. Only authorized users and applications should have access to sensitive data. To mitigate this risk, ensure all Object Storage buckets are configured with appropriate access control lists, restricting access to only trusted entities. Regularly review and audit bucket permissions. Employ least privilege access, granting only necessary permissions to specific users or groups. Implement strong authentication and authorization mechanisms.

## Remediation

Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Click on the Edit Visibility Select Visibility as Private Click Save Changes
