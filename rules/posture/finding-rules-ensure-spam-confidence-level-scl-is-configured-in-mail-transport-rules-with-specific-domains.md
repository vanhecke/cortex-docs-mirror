# Ensure Spam confidence level (SCL) is configured in mail transport rules with specific domains

ID: posture/finding-rules-ensure-spam-confidence-level-scl-is-configured-in-mail-transport-rules-with-specific-domains
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure the Spam Confidence Level (SCL) in mail rules for specific domains to effectively filter and manage spam, reducing email threats. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To modify SCL in mail transport rules so they do not allow any specific domains: Navigate to Exchange admin center https://admin.exchange.microsoft.com. Click to expand Mail Flow and then select Rules. For each rule that allows specific domains, set the spam confident level (SCL) to 0 or greater. In "Do the following" section, select "Modify the message properties" and "set the spam confidence level (SCL)" and set to at least 0 (specifying the action for this domain, read more in the references attached below, some options may entirely block mail from this domain). References: Spam confidence level Microsoft Learn Best practices for configuring mail flow rules in Exchange Online Microsoft Learn Mail flow rules (transport rules) in Exchange Online Microsoft Learn
