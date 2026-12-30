# Web Terminal

ID: posture/finding-rules-web-terminal
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Web terminal provides a convenient and highly interactive way to run shell commands in a command-line interface (CLI), including Databricks CLI commands, to take actions on Databricks objects programmatically. It's especially useful for advanced use cases, such as batch operations on multiple files, which existing user interfaces (UIs) might No fully support. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to Databricks Administration. In the sidebar, click on Settings. Click the Compute tab. Click the Web terminal toggle and off.
