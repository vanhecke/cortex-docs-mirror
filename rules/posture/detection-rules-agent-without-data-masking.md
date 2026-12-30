# Agent without Data Masking

ID: posture/detection-rules-agent-without-data-masking
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

We've identified an agent that does not have data masking enabled. Data masking prevents sensitive information such as PII, credentials, or confidential data from being exposed in agent responses or logs. Without data masking, the agent may inadvertently leak sensitive data to unauthorized users or external systems.

## Response

Remediation Instructions: Log in to your Salesforce org as an administrator. Navigate to Setup by clicking the gear icon in the top-right corner. In the Quick Find box, search for 'Data Mask' and select 'Data Mask' under the Einstein or Security section. Review the existing data masking rules and ensure that sensitive field types (PII, financial data, health information) are covered. In the Quick Find box, search for 'Agents' and select 'Agents' under the Einstein section. Select the affected agent from the list. In the agent's configuration, locate the 'Data Security' or 'Data Masking' section and enable 'Data Masking'. Select the appropriate masking rules or patterns to apply to sensitive fields exposed through the agent's responses. Click Save to apply the changes. Test the agent to confirm that sensitive data is masked in its responses.
