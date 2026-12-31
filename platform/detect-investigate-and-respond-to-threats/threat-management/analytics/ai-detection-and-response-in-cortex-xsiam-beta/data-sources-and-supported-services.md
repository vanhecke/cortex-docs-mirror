# Data sources and supported services
> Review data sources and supported services for AI Detection & Response in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/analytics/ai-detection-and-response-in-cortex-xsiam-beta/data-sources-and-supported-services, cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/analytics/ai-detection-and-response-in-cortex-xdr/data-sources-and-supported-services, cortex-cloud-runtime-security/threat-management/analytics/ai-detection-and-response-in-cortex-cloud/data-sources-and-supported-services

AIDR uses multiple data sources to gain visibility into AI usage in the cloud and identify AI-specific threats. Cloud audit logs are used for infra-level detections, such as model theft, denial of ML service, and training data poisoning. Cloud audit logs can be collected using existing data collectors. At this time, prompt logs are used to detect which models are being used.

[only XSIAM CLOUD-RT]

See [Collect prompt logs](collect-prompt-logs.md) for instructions on configuring prompt log collection.

[/only]

[only XDR]

See Collect prompt logs for instructions on configuring prompt log collection.

[/only]

The following AI/ML managed services are supported:

* AWS: Amazon Bedrock, SageMaker
* Azure: Open AI
* GCP: VertexAI
