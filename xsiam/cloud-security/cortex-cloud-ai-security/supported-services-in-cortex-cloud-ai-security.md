---
description: Review platforms and services supported by AI Security in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Supported services in Cortex Cloud AI Security

{% hint style="info" %}
Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.
{% endhint %}

The following lists the various services that are compatible with Cloud AI Security, detailing the specific platforms and services where Cloud AI Security can be effectively used to ensure security and compliance:

* **AWS:** Amazon Bedrock, Amazon Bedrock AgentCore, Amazon SageMaker AI, Amazon S3 Vectors
*   **Azure:** Azure AI Foundry, Azure OpenAI, Azure AI Search

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>Using outpost scan mode is mandatory for full AI asset discovery in Azure. In addition, DSPM must be enabled. Note that you can enable DSPM while disabling it for all non-AI services. For more information, see <a href="../../configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/manage-instances/how-to-configure-the-scanning-settings-for-supported-services">How to configure the scanning settings for supported services</a> and <a href="../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding">Cloud service provider onboarding</a>.</p></div>
* **GCP:** Vertex AI, Gemini Enterprise Agent Platform
* Self-managed AI models
* [SaaS AI Agents](../cortex-cloud-saas-security/saas-ai-agent-security)
*   MCP servers

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>MCP server discovery requires Agentless Disk Scanning (ADS) and DSPM to be enabled.</p></div>
