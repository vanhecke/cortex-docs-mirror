# Agentic Endpoint Security module

Path: Cortex XSIAM Documentation > Protect your endpoints > Agentic Endpoint Security module
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/cortex-aes
Products: cortex-xsiam
Summary: Learn about the Agentic Endpoint Security (AES) module.
> **Note:** ### Notice
>
> **Note:** Requires the standalone Agentic Endpoint Security (AES) license.

The Agentic Endpoint Security (AES) module secures the non-binary attack surface on your endpoints, including AI agents, AI coding tools, MCP servers, IDE extensions, browser plugins, and code packages such as npm and pip. These tools often bypass traditional endpoint protection and run with the user's privileges, with access to source code, credentials, and data.

## How the AES module works

The AES module runs as part of the Cortex XDR agent, so you don't need to install a separate sensor. With the AES module, you can:

* **Discover agentic software**: See the AI agents, AI coding tools, MCP servers, IDE extensions, browser plugins, and code packages running on each endpoint.
* **Assess risk**: Evaluate the risk of each item that the AES module discovers.
* **Remediate risks**: Remove or block risky software automatically, based on the policies that you define in the AES module.

To turn on the AES module for an endpoint, set **AES run-mode** to **Enabled** in the Agent Settings profile that applies to the endpoint. For more information, see [Set up agent settings profiles](endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles.md).

In the AES module, you define policies and review discovered software and findings. To open the AES module in your Cortex XSIAM tenant or standalone Cortex AES tenant, select **Modules** → **Agentic Endpoint Security**. For information about using the AES module, see [Agentic Endpoint Security with Koi](https://docs.koi.ai/).

## Licensing

In Cortex Gateway, either pair Cortex AES with your Cortex XSIAM tenant, or activate a standalone Cortex AES tenant. For more information, see [Activate Cortex AES](cortex-aes/activate-a-cortex-aes-tenant.md). Pairing requires Cortex XSIAM Enterprise, Cortex XSIAM Premium, or the Enterprise Runtime Security (XDR) add-on.

For more information about Cortex XSIAM licenses, see [Cortex XSIAM product licenses](../learn-about-cortex-xsiam/cortex-xsiam-product-licenses.md).

## Supported agent types

In your Cortex XSIAM tenant, the AES module runs on Standard [agents](endpoint-security/install-and-manage-endpoints.md) on Windows, macOS, and Linux, alongside all other Cortex XDR agent capabilities. A standalone Cortex AES tenant supports only Targeted agents, which run the AES module without the other capabilities and require Cortex XDR agent 9.4 or later.
