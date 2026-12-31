# Web Terminal
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT
FID: 160000878
FType: Web Terminal is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/web-terminal

## Description

Web terminal provides a convenient and highly interactive way to run shell commands in a command-line interface (CLI), including Databricks CLI commands, to take actions on Databricks objects programmatically. It's especially useful for advanced use cases, such as batch operations on multiple files, which existing user interfaces (UIs) might No fully support. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to Databricks Administration. In the sidebar, click on Settings. Click the Compute tab. Click the Web terminal toggle and off.
