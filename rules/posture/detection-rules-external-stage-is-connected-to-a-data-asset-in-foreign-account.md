# External Stage Is Connected to a Data Asset in Foreign Account
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: SNOWFLAKE_STAGE
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/external-stage-is-connected-to-a-data-asset-in-foreign-account

## Description

Snowflake external stage is configured to use a storage asset located in a foreign account, increasing the risk of data exposure to unauthorized third parties.

## Remediation

Manual steps: Snowflake Stage - Delete the External Stage: Sign in to the Snowflake environment. Navigate to the SQL Worksheet, or any other Snowflake feature that allows to execute commands on the objects in the environment. Delete the stage with the following command: DROP STAGE {entity}.{entity}.{entity};. If needed, create a new stage with the CREATE STAGE.
