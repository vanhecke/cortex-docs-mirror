# Sensitive Snowflake Database Without Automatic Backups

ID: posture/detection-rules-sensitive-snowflake-database-without-automatic-backups
Severity: Low
Type: Detection
MITRE: T1485 (T1485) (T1485)
Tactics: TA0040 (TA0040) (TA0040)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Snowflake database marked as sensitive is not configured with automatic backups, increasing risk of data loss in case of accidental deletion or corruption.

## Response

Manual steps: Snowflake Database - Set Automatic Backups for the Snowflake Database: Sign in to the Snowflake environment. Navigate to the SQL Worksheet, or any other Snowflake feature that allows to execute commands on the objects in the environment. Set the minimum retention time to a longer period. For that, run the command alter database {entity} set MIN_DATA_RETENTION_TIME_IN_DAYS=90; This command ensures that Snowflake's Time Travel feature can restore the database to any state from the past 90 days. Snowflake Database - Remove Sensitive Data From the Database: Sign in to the Snowflake environment. Navigate to the SQL Worksheet, or any other Snowflake feature that allows to execute commands on the objects in the environment. Explore the data in the {entity} database and identify the sensitive data. Delete or redact the sensitive data from the database.
