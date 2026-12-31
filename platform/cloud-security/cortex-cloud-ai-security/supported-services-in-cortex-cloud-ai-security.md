# Supported services in Cortex AI Security
> Review platforms and services supported by AI Security in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/cloud-security/cortex-cloud-ai-security/supported-services-in-cortex-cloud-ai-security, cortex-cloud-posture-management/cortex-cloud-ai-security/supported-services-in-cortex-cloud-ai-security, cortex-cloud-runtime-security/cortex-cloud-ai-security/supported-services-in-cortex-cloud-ai-security

[only XSIAM]

[shared B0020]

[/only]

The following lists the various services that are compatible with Cloud AI Security, detailing the specific platforms and services where Cloud AI Security can be effectively used to ensure security and compliance:

* **AWS:** Amazon Bedrock, Amazon Bedrock AgentCore, Amazon SageMaker AI, Amazon S3 Vectors
*   **Azure:** Azure AI Foundry, Azure OpenAI, Azure AI Search

    **Note**
Using outpost scan mode is mandatory for full AI asset discovery in Azure. In addition, DSPM must be enabled. Note that you can enable DSPM while disabling it for all non-AI services. For more information, see [How to configure the scanning settings for supported services](../../configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/manage-instances/how-to-configure-the-scanning-settings-for-supported-services.md) and [Cloud service provider onboarding](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding.md).

[only XSIAM]

* **GCP:** Vertex AI, Gemini Enterprise Agent Platform
* Self-managed AI models
* [SaaS AI Agents](../cortex-cloud-saas-security/saas-ai-agent-security.md)
*   MCP servers

[/only]

[only CLOUD-PM CLOUD-RT]

* **GCP:** Vertex AI, Gemini Enterprise Agent Platform
* Self-managed AI models
* SaaS AI Agents
*   MCP servers

[/only]

    **Note**
MCP server discovery requires Agentless Disk Scanning (ADS) and DSPM to be enabled.
