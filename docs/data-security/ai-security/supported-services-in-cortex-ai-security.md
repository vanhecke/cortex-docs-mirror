# Supported services in Cortex AI Security

Path: Cortex Data Security Documentation > AI Security > Supported services in Cortex AI Security
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/ai-security/supported-services-in-cortex-ai-security
Products: cortex-data-security
Summary: A list of platforms and services that are compatible with Cortex AI Security.
The following lists the various services that are compatible with Cortex AI Security, detailing the specific platforms and services where Cortex AI Security can be effectively used to ensure security and compliance:

* **AWS:** Amazon Bedrock, Amazon Bedrock AgentCore, Amazon SageMaker AI, Amazon S3 Vectors
*   **Azure:** Azure AI Foundry, Azure OpenAI, Azure AI Search

    > **Note:**
> Using outpost scan mode is mandatory for full AI asset discovery in Azure. In addition, DSPM must be enabled. Note that you can enable DSPM while disabling it for all non-AI services. For more information, see [How to configure the scanning settings for supported services](../onboard-and-configure/post-onboarding/how-to-configure-the-scanning-settings-for-supported-services.md) and [Cloud service provider onboarding](../onboard-and-configure/csp-onboarding.md).

* **GCP:** Vertex AI, Gemini Enterprise Agent Platform
* Self-managed AI models
* SaaS AI Agents
*   MCP servers

    > **Note:**
> MCP server discovery requires Agentless Disk Scanning (ADS) and DSPM to be enabled.
