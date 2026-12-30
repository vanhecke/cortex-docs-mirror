# Data sources and supported services

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Threat management > Analytics > AI Detection & Response in Cortex XSIAM > Data sources and supported services
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/analytics/ai-detection-and-response-in-cortex-xsiam-beta/data-sources-and-supported-services
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/threat-management/analytics/ai-detection-and-response-in-cortex-cloud/data-sources-and-supported-services
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Review data sources and supported services for AI Detection & Response in Cortex XSIAM.

AIDR uses multiple data sources to gain visibility into AI usage in the cloud and identify AI-specific threats. Cloud audit logs are used for infra-level detections, such as model theft, denial of ML service, and training data poisoning. Cloud audit logs can be collected using existing data collectors. At this time, prompt logs are used to detect which models are being used.

See [Collect prompt logs](collect-prompt-logs.md) for instructions on configuring prompt log collection.

The following AI/ML managed services are supported:

* AWS: Amazon Bedrock, SageMaker
* Azure: Open AI
* GCP: VertexAI
