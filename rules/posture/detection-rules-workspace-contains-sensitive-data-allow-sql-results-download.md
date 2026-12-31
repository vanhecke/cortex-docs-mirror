# Workspace Contains Sensitive Data Allow SQL Results Download
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: DATABRICKS_WORKSPACE
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/workspace-contains-sensitive-data-allow-sql-results-download

## Description

This rule detects Databricks workspaces that contain sensitive data while also allowing users to download results from the SQL editor. This configuration poses a critical data exfiltration risk by providing a simple, often unmonitored method for moving sensitive information outside the governed cloud environment. Disabling this feature is a crucial step to prevent data leakage.

## Remediation

Manual steps: Databricks Workspace - Disable SQL Results Download in Databricks Workspace: Sign in to the Databricks account console as an account admin. In the left-hand navigation, select Workspaces and choose the workspace {entity}. Navigate to the Settings for the selected workspace. In the left-hand navigation click on the Security section. Locate the option Allow users to download SQL query results. Uncheck or disable this option to prevent downloading of SQL query results containing sensitive data. Click Save to apply the changes.
