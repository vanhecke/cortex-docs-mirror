# Catalog Contains Sensitive Data Without Isolation
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: DATABRICKS_CATALOG
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1213 (T1213)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/catalog-contains-sensitive-data-without-isolation

## Description

This rule identifies Databricks catalogs with sensitive data that are shared across all workspaces. This practice undermines the principle of least privilege by making sensitive information widely available, thus expanding the attack surface and increasing the risk of data breaches. Effective data governance requires limiting sensitive data access to only the necessary environments.

## Remediation

Manual steps: Databricks Catalog - Disable 'All Workspaces Have Access' for Sensitive Catalog: Sign in to the Databricks workspace that is attached to the metastore hosting the catalog. In the left sidebar, click Data (Catalog Explorer). Select the catalog {entity} that contains sensitive data. Go to the Workspaces tab for the catalog. Locate the setting All workspaces have access. Disable or uncheck this option so that the catalog is inaccessible to all workspaces by default.
