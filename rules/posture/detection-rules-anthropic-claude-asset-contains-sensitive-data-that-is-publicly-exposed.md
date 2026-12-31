# Anthropic Claude Asset Contains Sensitive Data that is Publicly Exposed
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: CLAUDE_PERSONAL_WORKSPACE; CLAUDE_PROJECT
Clouds: ANTHROPIC
FID: 80000033
FType: Asset contains a File that is publicly exposed
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/anthropic-claude-asset-contains-sensitive-data-that-is-publicly-exposed

## Description

This rule detects Anthropic Claude projects and personal workspace conversations that contain sensitive data and are publicly exposed via public share links. Public Claude share URLs are accessible to anyone on the internet who has the link, posing a significant risk of unauthorized data exposure.

## Remediation

Remediation Instructions: Sign in to Claude. Open the project/conversation → 'Share' → revoke the public link ('Delete link' / 'Stop sharing'). Confirm the asset is restricted to 'You' or 'Your organization only'. Alternatively, at the org level: Settings → Organization → Sharing & privacy → disable public-link sharing.
