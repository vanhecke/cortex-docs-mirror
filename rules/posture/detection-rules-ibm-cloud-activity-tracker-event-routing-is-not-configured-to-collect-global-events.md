# IBM Cloud Activity Tracker Event Routing is not configured to collect global events
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_ACTIVITY_TRACKER_ROUTE; IBM_IAM_ACCOUNT
Clouds: IBM_CLOUD
FID: 60000770
FType: IBM Cloud Activity Tracker Event Routing is not configured to collect global events
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-activity-tracker-event-routing-is-not-configured-to-collect-global-events

## Description

Activity Tracker event routing configured without a route covering the global location leaves account-wide and global-scope events undelivered to any logging target, creating a blind spot in the audit trail. Activity Tracker collects management events describing who performed which action against which resource. Routes determine which locations are forwarded to a target such as a Cloud Object Storage bucket or an Event Streams topic. Services that emit events against the global location, including account settings, access management and catalogue operations, are only captured when a route explicitly lists that location or uses a wildcard. Where no such route exists, those events are generated but never retained, so an attacker modifying account configuration or access policies leaves no durable record. Absent global coverage, incident responders cannot reconstruct changes to identity, policy or account settings, and detections that depend on management-event telemetry silently return nothing. The gap is invisible during normal operation because regional events continue to arrive, giving a false impression that auditing is complete. Compliance regimes requiring a complete, tamper-evident administrative audit trail are not satisfied. Define at least one Activity Tracker route whose rules include the global location, or a wildcard that covers it, and direct it to a retained target. Verify that events from account-level operations appear at that target after the change, and monitor for routes being deleted or narrowed.

## Remediation

Manual steps: IBM IAM Account, IBM Activity Tracker Route - Manual remediation steps: To configure an Activity tracker route to collect global events, please follow the below URL. Please make sure to provide location value either as 'global' or '*' to make the route collect global service events.: https://cloud.ibm.com/docs/atracker?topic=atracker-route_v2&interface=cli#route-create-cli
