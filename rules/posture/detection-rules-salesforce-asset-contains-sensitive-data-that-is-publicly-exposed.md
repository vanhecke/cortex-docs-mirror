# Salesforce Asset Contains Sensitive Data that is Publicly Exposed
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: SALESFORCE_KNOWLEDGE_BASE; SALESFORCE_USER_CHATTER; SALESFORCE_USER_STORAGE
Clouds: SALESFORCE
FID: 80000033
FType: Asset contains a File that is publicly exposed
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/salesforce-asset-contains-sensitive-data-that-is-publicly-exposed

## Description

This rule detects Salesforce assets (Files in User Storage, Chatter posts, Knowledge articles) containing sensitive data that are publicly exposed via public file links, public Chatter groups, or unauthenticated Knowledge channels. Public exposure increases the risk of data breaches and compliance violations.

## Remediation

Remediation Instructions: For Files: Files → 'Share' → delete 'Public Link' entries → set privacy to 'Privately Shared'. For Chatter: convert public groups to Private; delete/edit posts with sensitive content. For Knowledge: edit article → deselect Public/Customer/Partner channels → Save and Publish. Alternatively, restrict org-wide via Setup → Sharing Settings and Setup → Salesforce Files → General Settings.
