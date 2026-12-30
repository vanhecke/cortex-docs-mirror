# Enable Snowflake output connection

ID: posture/finding-rules-enable-snowflake-output-connection
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Create a remote connection using the Snowflake output connector to write data from CRM Analytics to a Snowflake table. Then, use Sync Out to push raw data from CRM Analytics to Snowflake, or a Data Prep recipe output node to push transformed data. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: From Setup, in the Quick Find box, enter Analytics, select Analytics, and then Settings. Set 'Enable Snowflake output connection' to the suggested value. Click Save.
