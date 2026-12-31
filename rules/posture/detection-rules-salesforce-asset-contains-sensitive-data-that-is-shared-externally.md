# Salesforce Asset Contains Sensitive Data that is Shared Externally
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: SALESFORCE_KNOWLEDGE_BASE; SALESFORCE_USER_CHATTER; SALESFORCE_USER_STORAGE
Clouds: SALESFORCE
FID: 80000034
FType: Asset contains a File that is shared with External User
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/salesforce-asset-contains-sensitive-data-that-is-shared-externally

## Description

This rule detects Salesforce assets (Files in User Storage, Chatter posts, Knowledge articles) containing sensitive data that are shared with external community/portal users or via external channels. Organizations should restrict external visibility on these surfaces.

## Remediation

Remediation Instructions: For Files: 'Share' → remove external users and delete public links. For Chatter: remove external members; disable 'Allow Customers'; delete/edit sensitive posts. For Knowledge: deselect Customer/Partner/Public KB channels. Alternatively, restrict org-wide via Setup → Sharing Settings (External OWDs → Private).
