# Workspace Contains Sensitive Data Allow Notebooks Results Download
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: DATABRICKS_WORKSPACE
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/workspace-contains-sensitive-data-allow-notebooks-results-download

## Description

This rule detects Databricks workspaces that contain sensitive data while also permitting users to download notebook cell results. This configuration poses a severe data exfiltration risk, as it allows sensitive information to be easily moved outside the governed and audited cloud environment to local machines. Disabling this feature is a fundamental control for preventing data leakage.

## Remediation

Manual steps: Databricks Workspace - Disable Notebook Results Download in Databricks Workspace: Sign in to the Databricks account console as an account admin. In the left-hand navigation, select Workspaces and choose the workspace {entity}. Navigate to the Settings for the selected workspace. In the left-hand navigation click on the Security section. Locate the option Allow users to download Notebook query results. Uncheck or disable this option to prevent downloading of Notebook results containing sensitive data. Click Save to apply the changes.
