# OCI Object Storage Bucket has object Versioning disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_OBJECT_STORAGE_BUCKET
Clouds: OCI
FID: 60000479
FType: OCI Object Storage Bucket has object Versioning disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-object-storage-bucket-has-object-versioning-disabled

## Description

Object storage buckets without object versioning enabled are susceptible to data loss from accidental or malicious deletions. This misconfiguration leaves sensitive data vulnerable and exposes the organization to potential data breaches and compliance violations. Object versioning in OCI Object Storage maintains a history of all object changes. Disabling this feature removes the ability to restore accidentally deleted objects or recover from malicious data modification. Attackers could exploit this lack of versioning to permanently delete crucial data, disrupting business operations and potentially leading to significant financial losses. The impact of this misconfiguration ranges from minor data loss to complete data destruction, depending on the sensitivity and criticality of the affected objects. Implementing object versioning provides a robust data recovery mechanism, mitigating the risk of permanent data loss and ensuring business continuity. It's a crucial security best practice for maintaining data integrity and compliance. To mitigate this risk, enable object versioning on all OCI Object Storage buckets. Regularly review bucket configurations to ensure this setting remains enabled and actively monitor for any unauthorized access or deletion attempts. Consider implementing a robust access control strategy, limiting access to only authorized users and utilizing appropriate security groups.

## Remediation

Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu 4.On the details page, find Object versioning under Features. If object versioning is listed as Disabled or Suspended, select Enable. 5.Select Enable versioning in the Enable object versioning confirmation box.
