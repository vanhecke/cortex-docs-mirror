# Metastore Contains Sensitive Information Allows Delta Sharing Recipient Token Lifetime Without Expiration
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: DATABRICKS_METASTORE
GenFinding: no
Tactic: TA0003 (TA0003)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/metastore-contains-sensitive-information-allows-delta-sharing-recipient-token-lifetime-without

## Description

This rule detects Databricks Unity Catalogs that contain sensitive data and are set to generate Delta Sharing recipient tokens with an indefinite lifetime. Non-expiring tokens are a significant security risk, as they provide permanent access to shared data if compromised. Enforcing a mandatory and reasonable token lifetime is a critical security control to reduce the risk of unauthorized long-term data access.

## Remediation

Manual steps: Databricks Metastore - Set Expiration for Delta Sharing Recipient Tokens: Sign in to the Databricks account console as an account admin. In the left-hand navigation, go to Catalog. Select the Metastore {entity} that contains sensitive data. Go to the Recipients tab to view all external sharing recipients. Under the Delta Sharing recipient token lifetime section. Click on Edit. Set a reasonable expiration period for the recipient’s token (for example, 30 days or 90 days) to avoid indefinite access. Click Save to enforce the token lifetime restriction.
