# Enable concurrency limit sharing between dataflows and recipes.

ID: posture/finding-rules-enable-concurrency-limit-sharing-between-dataflows-and-recipes
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allocate your dataflow concurrency towards recipe jobs to meet your orchestration needs. For example, instead of being limited to running two dataflows and one recipe at a time, you can share dataflow concurrency towards recipes and run three recipes at the same time. This reduces the load on your Salesforce instance. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: From Setup, in the Quick Find box, enter Analytics, and select Settings. Select Enable concurrency limit sharing between dataflows and recipes and save.
