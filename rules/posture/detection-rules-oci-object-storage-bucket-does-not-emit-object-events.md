# OCI Object Storage bucket does not emit object events
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_OBJECT_STORAGE_BUCKET
Clouds: OCI
FID: 60000473
FType: OCI Object Storage bucket does not emit object events
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-object-storage-bucket-does-not-emit-object-events

## Description

OCI Object Storage buckets lacking object event emission represent a significant security risk. Failure to monitor these events prevents timely detection of unauthorized access or data modifications within the bucket. Object storage buckets are used to store various types of data. Disabling object event emission prevents logging of crucial activities like object creation, deletion, or modification. This lack of visibility hinders incident response and allows attackers to remain undetected, potentially leading to data breaches or unauthorized data manipulation. The impact of this misconfiguration is substantial, ranging from data loss and exfiltration to regulatory non-compliance. Enabling object event emission provides crucial audit trails and facilitates proactive threat detection, enhancing overall security posture. Without event monitoring, security teams are blind to malicious activities within the storage bucket. To mitigate this, ensure all OCI Object Storage buckets are configured to emit object events. Regularly review and audit these settings to verify their functionality and address any misconfigurations promptly.

## Remediation

Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Next to Emit Object Events, click Edit. In the dialog box, select EMIT OBJECT EVENTS (to enable). Click Save Changes.
