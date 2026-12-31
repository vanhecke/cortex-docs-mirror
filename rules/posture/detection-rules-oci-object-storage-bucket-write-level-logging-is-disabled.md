# OCI Object Storage Bucket write level logging is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_OBJECT_STORAGE_BUCKET
Clouds: OCI
FID: 60000974
FType: OCI Object Storage Bucket write level logging is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-object-storage-bucket-write-level-logging-is-disabled

## Description

Object storage buckets without write-level logging lack crucial audit trails, increasing the risk of undetected data breaches and unauthorized modifications. Oracle Cloud Infrastructure (OCI) Object Storage provides write-level logging to track changes to objects within buckets. Disabling this feature eliminates the record of object modifications, hindering incident response and compliance efforts. Attackers could covertly alter or delete data without detection, potentially leading to data loss or regulatory violations. The impact of this misconfiguration is a significant blind spot in security monitoring. Without logging, identifying malicious activity or accidental data changes becomes extremely difficult, leading to delayed incident response and potential data breaches. Enabling write-level logging provides a comprehensive audit trail for improved security posture and compliance adherence. To mitigate this, ensure write-level logging is enabled for all OCI Object Storage buckets. Regularly review and audit these logs for suspicious activity. Implement a robust security information and event management (SIEM) system to analyze the logs and trigger alerts on unusual events.

## Remediation

First, ensure a destination Log Group exists. If you need to create one, create a log group by the following steps: Login to the OCI Console Open the navigation menu, go to 'Observability & Management', and under 'Logging', click 'Log Groups'. Click the 'Create Log Group' button in the middle of the screen Select the relevant compartment to place these logs Type a name for the log group in the 'Name' box. Add an optional description in the 'Description' box Click the 'Create' button in the lower left hand corner Second, enable Object Storage write log logging for reported bucket by the following steps: Login to the OCI Console Open the navigation menu, go to 'Observability & Management', and under 'Logging', click 'Logs'. Click the 'Enable Service Log' button in the middle of the screen Select the relevant resource compartment Select ‘Object Storage’ from the Service drop-down menu Select the reported bucket from the ‘Resource’ drop-down menu Select ‘Write Access Events’ from the ‘Log Category’ drop-down menu Type a name for your Object Storage write log in the ‘Log Name’ drop-down menu Click the ‘Enable Log’ button in the lower left hand corner
