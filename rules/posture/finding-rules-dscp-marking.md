# DSCP marking
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002479
FType: DSCP marking is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/dscp-marking

## Description

DSCP can improve network performance and reliability by streamlining data transmission. It can also help reduce congestion and determine which packets to drop before a queue fills up. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Sign in to the Zoom web portal as an admin. Go to Account Management > Account Settings. Click the Meeting tab. Under "In Meeting (Advanced)", find "DSCP marking". Toggle the setting.
