# Sensitive Snowflake Database Has Data Flowing Outside of California
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: SNOWFLAKE_DATABASE
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-snowflake-database-has-data-flowing-outside-of-california

## Description

Sensitive Snowflake database located in California is connected to an external stage that uses a storage asset located outside of California. This configuration may violate CPRA compliance by allowing data to flow across regional boundaries without proper controls.

## Remediation

Manual steps: Snowflake Database - Delete the Stage to Prevent Flow of Data Out of California: Sign in to the Snowflake environment. Navigate to the SQL Worksheet, or any other Snowflake feature that allows to execute commands on the objects in the environment. Delete the stage with the following command: DROP STAGE {entity}.{entity}.{entity};. If needed, create a new stage with the CREATE STAGE.
