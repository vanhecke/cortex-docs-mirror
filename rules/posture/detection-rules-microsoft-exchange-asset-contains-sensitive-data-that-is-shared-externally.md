# Microsoft Exchange Asset Contains Sensitive Data that is Shared Externally
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: MICROSOFT_EXCHANGE_MAILBOX
Clouds: MICROSOFT_OFFICE_365
FID: 80000034
FType: Asset contains a File that is shared with External User
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/microsoft-exchange-asset-contains-sensitive-data-that-is-shared-externally

## Description

This rule detects Microsoft Exchange mailboxes holding emails or attachments that contain sensitive data and were shared with recipients outside the organization. External mail delivery of sensitive content increases the risk of unauthorized disclosure, data breaches, and compliance violations, and cannot be undone through message recall. Organizations should block external delivery of sensitive mail through Exchange mail flow rules and Purview DLP policies.

## Remediation

Remediation Instructions: Open 'Sent Items' in Outlook (or use the Cloud URL in the Evidence section) and locate the message by its subject. Review the To, Cc, and Bcc recipients and identify the external addresses. Attempt Message Recall, but note it does not work for external recipients — treat the data as disclosed. Delete the message and purge it from 'Recover deleted items'; use Microsoft Purview eDiscovery with a Hard delete purge to remove every copy tenant-wide. To prevent recurrence, add an Exchange mail flow rule that blocks or encrypts sensitive messages sent outside the organization, disable automatic external forwarding in the anti-spam outbound policy, and enforce a Purview DLP policy on the Exchange email location.
