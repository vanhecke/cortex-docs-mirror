# AI API Key Found in Serverless Function

ID: posture/finding-rules-ai-api-key-found-in-serverless-function
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This serverless function stores an AI provider API key in its environment variables, where it can be exposed to anyone with access to the function's configuration.
