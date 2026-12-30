# External Stage Is Connected to a Data Asset in Foreign Account

ID: posture/detection-rules-external-stage-is-connected-to-a-data-asset-in-foreign-account
Severity: Medium
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Snowflake external stage is configured to use a storage asset located in a foreign account, increasing the risk of data exposure to unauthorized third parties.

## Response

Manual steps: Snowflake Stage - Delete the External Stage: Sign in to the Snowflake environment. Navigate to the SQL Worksheet, or any other Snowflake feature that allows to execute commands on the objects in the environment. Delete the stage with the following command: DROP STAGE {entity}.{entity}.{entity};. If needed, create a new stage with the CREATE STAGE.
