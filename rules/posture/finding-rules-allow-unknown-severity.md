# Allow Unknown Severity

ID: posture/finding-rules-allow-unknown-severity
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The "Allow Unknown Severity" option is a setting that can be used to handle situations where an incident's severity is not explicitly defined or cannot be automatically determined. Set to Unknown- since it’s unclear whether customers are being impacted and how related services are being impacted. See the in-app description of what each severity level means and follow your team’s guidelines. Recommended Value: Should not be equal to [ ]

## Response

Remediation Instructions: Navigate to Incident Management in Datadog. Open Incident Settings. Look for a toggle or option labeled "Allow Unknown Severity" under the severity settings. Enable or disable the setting as needed.
