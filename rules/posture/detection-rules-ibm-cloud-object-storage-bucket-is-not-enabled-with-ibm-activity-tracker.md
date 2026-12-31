# IBM Cloud Object Storage bucket is not enabled with IBM Activity Tracker
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_CLOUD_OBJECT_STORAGE_BUCKET
Clouds: IBM_CLOUD
FID: 60000779
FType: IBM Cloud Object Storage bucket is not enabled with IBM Activity Tracker
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-object-storage-bucket-is-not-enabled-with-ibm-activity-tracker

## Description

Object Storage buckets without activity tracking enabled for both read and write data events provide no record of who accessed or modified stored objects, removing the primary evidence source for investigating data exposure. Activity tracking records data-plane operations against a bucket, distinguishing object reads from object writes and attributing each to an identity. Management-plane logging alone captures configuration changes but not the access itself, so a bucket can be read in full without producing a single event. Where read events in particular are not tracked, bulk retrieval of objects by a compromised credential is indistinguishable from no activity at all, and the organisation learns of the exposure only from an external source. The impact is a loss of detection and attribution. Incident responders cannot determine which objects were accessed, by whom, or over what period, so breach notification obligations cannot be scoped accurately. Detections that depend on object-access telemetry silently return nothing, and the absence of findings is easily mistaken for the absence of activity. Enable activity tracking on the bucket with both read and write data events configured, and route the events to a retained target. Confirm events appear after a test read and a test write, and monitor for the setting being disabled or narrowed to write events only.

## Remediation

Manual steps: IBM Cloud Object Storage Bucket - Manual remediation steps: To configure Activity Tracker on a Cloud Object Storage bucket, please follow the below URL. Please make sure to select 'Track data events' checkbox and select 'read & write' option from the Activity Tracker dropdown: https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-at#at-console-enable
