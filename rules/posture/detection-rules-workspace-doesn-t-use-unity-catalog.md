# Workspace Doesn't Use Unity Catalog
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: DATABRICKS_WORKSPACE
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/workspace-doesn-t-use-unity-catalog

## Description

This rule detects encryption keys that are used to protect sensitive data assets but do not have rotation enabled. Regularly rotating encryption keys helps prevent long-term exposure and limits the impact in the event of key compromise. Stale keys are a common target in ransomware attacks, as attackers may exploit long-lived credentials to maintain persistent access or to encrypt data with a compromised key. Organizations should enforce automatic key rotation policies to enhance the security of encrypted data.

## Remediation

Manual steps: Databricks Workspace - Enable Unity Catalog for Databricks Workspace: Sign in to the Databricks account console as an account admin. In the left-hand navigation, select Workspaces. Choose the workspace {entity} where Unity Catalog should be enabled. Click on Enable Unity Catalog or navigate to the Unity Catalog setup section. If prompted, configure an AWS IAM role (for AWS), Service Principal (for Azure), or GCP Service Account (for GCP) with the required permissions to access and manage data storage. Attach a metastore to the workspace and set it as the default catalog for data governance. Click Save or Confirm to enable Unity Catalog integration for the workspace.
