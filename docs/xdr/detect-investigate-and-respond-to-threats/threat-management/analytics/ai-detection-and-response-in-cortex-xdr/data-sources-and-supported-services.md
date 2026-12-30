# Data sources and supported services

Path: Cortex XDR Documentation > Detect, investigate, and respond to threats > Threat management > Analytics > AI Detection & Response in Cortex XDR > Data sources and supported services
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/analytics/ai-detection-and-response-in-cortex-xdr/data-sources-and-supported-services
Products: cortex-xdr
Summary: Configure data sources for AI-driven detection and response.
AIDR uses multiple data sources to gain visibility into AI usage in the cloud and identify AI-specific threats. Cloud audit logs are used for infra-level detections, such as model theft, denial of ML service, and training data poisoning. Cloud audit logs can be collected using existing data collectors. At this time, prompt logs are used to detect which models are being used.

See [Collect prompt logs](#UUID-9a055641-4799-54ce-6202-ec8cdce607f3) for instructions on configuring prompt log collection.

The following AI/ML managed services are supported:

* AWS: Amazon Bedrock, SageMaker
* Azure: Open AI
* GCP: VertexAI
