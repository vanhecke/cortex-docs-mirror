# Microsoft Exchange Asset Contains Sensitive Data that is Publicly Exposed
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: MICROSOFT_EXCHANGE_MAILBOX
Clouds: MICROSOFT_OFFICE_365
FID: 80000033
FType: Asset contains a File that is publicly exposed
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/microsoft-exchange-asset-contains-sensitive-data-that-is-publicly-exposed

## Description

This rule detects Microsoft Exchange mailboxes holding emails or attachments that contain sensitive data and are publicly exposed. Public exposure of mail content increases the risk of unauthorized access, data breaches, and compliance violations. Organizations should purge the exposed content and enforce data loss prevention policies on the Exchange email workload.

## Remediation

Remediation Instructions: Open the message in Outlook on the web (or via the Cloud URL in the Evidence section) and delete the offending attachment or the whole message. Empty 'Deleted Items' and purge it via 'Recover deleted items' so the content is not recoverable. To remove every copy tenant-wide, run a Microsoft Purview eDiscovery content search on the subject or InternetMessageId and apply a Purge with Hard delete. To prevent recurrence, create a Purview DLP policy on the Exchange email location that blocks or encrypts messages containing the reported sensitive information types, and review Exchange admin center → Mail flow for connectors permitting anonymous relay.
