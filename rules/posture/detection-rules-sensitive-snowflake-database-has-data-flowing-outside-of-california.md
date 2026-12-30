# Sensitive Snowflake Database Has Data Flowing Outside of California

ID: posture/detection-rules-sensitive-snowflake-database-has-data-flowing-outside-of-california
Severity: Medium
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sensitive Snowflake database located in California is connected to an external stage that uses a storage asset located outside of California. This configuration may violate CPRA compliance by allowing data to flow across regional boundaries without proper controls.

## Response

Manual steps: Snowflake Database - Delete the Stage to Prevent Flow of Data Out of California: Sign in to the Snowflake environment. Navigate to the SQL Worksheet, or any other Snowflake feature that allows to execute commands on the objects in the environment. Delete the stage with the following command: DROP STAGE {entity}.{entity}.{entity};. If needed, create a new stage with the CREATE STAGE.
