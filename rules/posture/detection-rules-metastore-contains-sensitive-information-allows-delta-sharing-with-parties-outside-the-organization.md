# Metastore Contains Sensitive Information Allows Delta Sharing with Parties Outside the Organization

ID: posture/detection-rules-metastore-contains-sensitive-information-allows-delta-sharing-with-parties-outside-the-organization
Severity: High
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Databricks Unity Catalogs that contain sensitive data and have enabled the Delta Sharing feature for external parties. This configuration creates a potential data exfiltration channel, as it allows data to be shared outside the organization's direct control. Proper governance requires that this capability be disabled by default on sensitive data stores and only enabled with strict oversight.

## Response

Manual steps: Databricks Metastore - Set Expiration for Delta Sharing Recipient Tokens: Sign in to the Databricks account console as an account admin. In the left-hand navigation, go to Catalog. Select the Metastore {entity} that contains sensitive data. Go to the Recipients tab to view all external sharing recipients. Under the Delta Sharing section. Disable Allow Delta Sharing with parties outside your organization.
