# Agentic Endpoint Security module
> Learn about the Agentic Endpoint Security (AES) module.
Applies to: XSIAM XDR
src: cortex-xsiam/protect-your-endpoints/cortex-aes, cortex-xdr/protect-your-endpoints/cortex-aes

**Note:**
### Notice

[only XSIAM]

Requires the standalone Agentic Endpoint Security (AES) license.

[/only]

[only XDR]

Requires the Cortex XDR ONE license or the standalone Agentic Endpoint Security (AES) license.

[/only]

The Agentic Endpoint Security (AES) module secures the non-binary attack surface on your endpoints, including AI agents, AI coding tools, MCP servers, IDE extensions, browser plugins, and code packages such as npm and pip. These tools often bypass traditional endpoint protection and run with the user's privileges, with access to source code, credentials, and data.

## How the AES module works

The AES module runs as part of the Cortex XDR agent, so you don't need to install a separate sensor. With the AES module, you can:

* **Discover agentic software**: See the AI agents, AI coding tools, MCP servers, IDE extensions, browser plugins, and code packages running on each endpoint.
* **Assess risk**: Evaluate the risk of each item that the AES module discovers.
* **Remediate risks**: Remove or block risky software automatically, based on the policies that you define in the AES module.

[only XSIAM]

To turn on the AES module for an endpoint, set **AES run-mode** to **Enabled** in the Agent Settings profile that applies to the endpoint. For more information, see [Set up agent settings profiles](endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles.md).

[/only]

[only XDR]

To turn on the AES module for an endpoint, set **AES run-mode** to **Enabled** in the Agent Settings profile that applies to the endpoint. For more information, see Set up agent settings profiles.

[/only]

In the AES module, you define policies and review discovered software and findings. To open the AES module in your Cortex tenant or standalone Cortex AES tenant, select **Modules** → **Agentic Endpoint Security**. For information about using the AES module, see [Agentic Endpoint Security with Koi](https://docs.koi.ai/).

## Licensing

[only XSIAM]

In Cortex Gateway, either pair Cortex AES with your Cortex XSIAM tenant, or activate a standalone Cortex AES tenant. For more information, see [Activate Cortex AES](cortex-aes/activate-a-cortex-aes-tenant.md). Pairing requires Cortex XSIAM Enterprise, Cortex XSIAM Premium, or the Enterprise Runtime Security (XDR) add-on.

For more information about Cortex XSIAM licenses, see [Cortex XSIAM product licenses](../learn-about-cortex-xsiam/cortex-xsiam-product-licenses.md).

[/only]

[only XDR]

* **Cortex XDR ONE**: Includes everything in Cortex XDR Pro, plus the AES module, in your Cortex XDR tenant. If you have Cortex XDR Pro, you can upgrade to Cortex XDR ONE.
* **Standalone AES license**: In Cortex Gateway, either pair Cortex AES with your Cortex XDR tenant, or activate a standalone Cortex AES tenant. For more information, see [Activate Cortex AES](cortex-aes/activate-a-cortex-aes-tenant.md).

If you upgrade a standalone Cortex AES tenant to Cortex XDR ONE, your AES module settings and data carry over to the upgraded tenant. Your agents keep the Targeted agent type until you [change their agent type to Standard](install-and-manage-endpoints/set-up-endpoint-protection/change-an-agent-type.md).

For more information about Cortex XDR licenses, see [Cortex XDR license plan](../learn-about-cortex-xdr/cortex-xdr-license-plan.md).

[/only]

## Supported agent types

[only XSIAM]

In your Cortex XSIAM tenant, the AES module runs on Standard agents on Windows, macOS, and Linux, alongside all other Cortex XDR agent capabilities. A standalone Cortex AES tenant supports only Targeted agents, which run the AES module without the other capabilities and require Cortex XDR agent 9.4 or later.

[/only]

[only XDR]

The AES module runs on Standard and Targeted agents on Windows, macOS, and Linux. On Standard agents, the AES module runs alongside all other Cortex XDR agent capabilities. Targeted agents run the AES module without them and require Cortex XDR agent 9.4 or later. A standalone Cortex AES tenant supports only Targeted agents.

[/only]
