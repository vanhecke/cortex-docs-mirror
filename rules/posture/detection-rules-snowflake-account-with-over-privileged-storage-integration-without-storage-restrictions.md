# Snowflake Account With Over-Privileged Storage Integration Without Storage Restrictions
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: SNOWFLAKE_ACCOUNT
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/snowflake-account-with-over-privileged-storage-integration-without-storage-restrictions

## Description

Snowflake account is configured with a storage integration that uses an over-privileged cloud identity without bucket-level access restrictions. This misconfiguration may allow unintended or broad access to cloud storage resources, increasing the risk of data exposure or misuse.

## Remediation

Manual steps: Snowflake Account - Limit the Storage Integration Allowed Locations: Sign in to the Snowflake environment. Navigate to the SQL Worksheet, or any other Snowflake feature that allows to execute commands on the objects in the environment. Change the STORAGE_ALLOWED_LOCATIONS attribute of the Storage Integration. This can be done with the ALTER STORAGE INTEGRATION command. Snowflake Account - Delete the Storage Integration: Sign in to the Snowflake environment. In the left panel, navigate click on Inegrations under Data. Identify the integration {entity}. Click on the three dots icon next to its name, and select Drop.
