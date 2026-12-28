---
description: A list of platforms and services that are compatible with Cortex AI Security.
tags:
  - cortex-data-security
---

# Supported services in Cortex AI Security

The following lists the various services that are compatible with Cortex AI Security, detailing the specific platforms and services where Cortex AI Security can be effectively used to ensure security and compliance:

* **AWS:** Amazon Bedrock, Amazon Bedrock AgentCore, Amazon SageMaker AI, Amazon S3 Vectors
*   **Azure:** Azure AI Foundry, Azure OpenAI, Azure AI Search

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>Using outpost scan mode is mandatory for full AI asset discovery in Azure. In addition, DSPM must be enabled. Note that you can enable DSPM while disabling it for all non-AI services. For more information, see <a href="../onboard-and-configure/post-onboarding/how-to-configure-the-scanning-settings-for-supported-services">How to configure the scanning settings for supported services</a> and <a href="../onboard-and-configure/csp-onboarding">Cloud service provider onboarding</a>.</p></div>
* **GCP:** Vertex AI, Gemini Enterprise Agent Platform
* Self-managed AI models
* SaaS AI Agents
*   MCP servers

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>MCP server discovery requires Agentless Disk Scanning (ADS) and DSPM to be enabled.</p></div>
