# Supported services in Cortex Cloud AI Security

Path: Cortex Cloud Runtime Security > Cortex Cloud AI Security > Supported services in Cortex Cloud AI Security
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-ai-security/supported-services-in-cortex-cloud-ai-security
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-ai-security/supported-services-in-cortex-cloud-ai-security
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: A list of platforms and services that are compatible with Cortex Cloud AI Security.

The following lists the various services that are compatible with Cortex Cloud AI Security, detailing the specific platforms and services where Cortex Cloud AI Security can be effectively used to ensure security and compliance:

* **AWS:** Amazon Bedrock, Amazon Bedrock AgentCore, Amazon SageMaker AI, Amazon S3 Vectors
*   **Azure:** Azure AI Foundry, Azure OpenAI, Azure AI Search

    > **Note:**
> Using outpost scan mode is mandatory for full AI asset discovery in Azure. In addition, DSPM must be enabled. Note that you can enable DSPM while disabling it for all non-AI services. For more information, see [How to configure the scanning settings for supported services](../cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/manage-instances/how-to-configure-the-scanning-settings-for-supported-services.md) and [Cloud service provider onboarding](../cortex-cloud-data-sources-and-connectors/cloud-service-provider-csp-onboarding.md).

* **GCP:** Vertex AI, Gemini Enterprise Agent Platform
* Self-managed AI models
* SaaS AI Agents
*   MCP servers

    > **Note:**
> MCP server discovery requires Agentless Disk Scanning (ADS) and DSPM to be enabled.
