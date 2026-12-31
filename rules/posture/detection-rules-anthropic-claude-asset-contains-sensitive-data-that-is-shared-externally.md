# Anthropic Claude Asset Contains Sensitive Data that is Shared Externally
Sev: High
Type: Detection
Cat: DATA
Module: SSPM
Assets: CLAUDE_PERSONAL_WORKSPACE; CLAUDE_PROJECT
Clouds: ANTHROPIC
FID: 80000034
FType: Asset contains a File that is shared with External User
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/anthropic-claude-asset-contains-sensitive-data-that-is-shared-externally

## Description

This rule detects Anthropic Claude projects and personal workspace conversations containing sensitive data that are accessible to users outside the organization, either via external member invitations or shared links distributed externally.

## Remediation

Remediation Instructions: Sign in to Claude. For projects: 'Share' → remove external-domain members and delete external share links. For personal-workspace conversations: 'Share' → 'Delete link'. Alternatively, at the org level: Settings → Organization → remove external members; Sharing & privacy → restrict to org-only and disable external invitations.
