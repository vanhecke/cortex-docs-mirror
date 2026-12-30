# Tools as an asset

Path: Cortex Cloud Application Security > Software supply chain security > Visibililty and inventory > Supply Chain assets > Tools as an asset
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/tools-as-an-asset
Products: cortex-cloud, appsec
Summary: Supply Chain: Gain full visibility by tracking detected tools in your environment and cross-referencing them against a catalog of Cortex-recognized, trusted technologies.
The Software supply chain tool inventory provides comprehensive visibility into the tools, services, and third-party integrations that operate across your software development and delivery processes. It includes two complementary inventories:

* [Supply Chain Tools](tools-as-an-asset/supply-chain-tools.md): Lists tools and their associated risk factors detected in your environment
* [Supply Chain Catalog](tools-as-an-asset/supply-chain-catalog.md): Cortex Cloud's centralized registry of recognized supply-chain tools and their associated risk factors

Together, these inventories allow you to assess tool usage, coverage, and security posture—identifying unused, vulnerable, or unapproved tools before they expand your attack surface.

## Execution environments

Cortex Cloud supports these Supply Chain Tool execution environments:

*   **Third party pipelines**: Third-party plugins integrated with Cortex Cloud, provide visibility into installations, locations, and CVE vulnerabilities within your pipeline environment. This allows for prioritized remediation, effectively reducing your attack surface by identifying and removing unused or vulnerable plugins.

    Supported pipeline environments include:

    * **GitHub Actions**
    * **Jenkins plugins**
    * **CircleCI Orbs**
    * **Azure Extensions**

    Additionally, these pipelines often incorporate third-party executables into their workflows. Cortex Cloud offers enhanced visibility into these third-party services, transforming unreadable data into actionable insights for improved security posture.
* **VCS third parties**: **VCS Apps**. Third-party applications and webhooks in your version control system. This enables removal of unused assets, management of permissions, and adherence to the principle of least privilege
* **Executables**: Standalone programs or scripts executed within your CI/CD pipelines. These may include custom scripts, third-party command-line tools, or other executable files. The inventory provides insights into their usage, deployment locations, and potential security risks
* **Remote Scripts (URL)**. Executable scripts fetched from a remote URL during pipeline execution. The inventory provides insights into their origin, usage, and potential security risks, addressing the unique challenges of untrusted remote code
* **Webhooks**: Automated, event-driven communications that trigger actions across your CI/CD pipeline and integrated services. Cortex Cloud provides an inventory of these webhooks, enabling you to assess their usage, coverage, and potential security risks
* **MCP servers**: Model Context Protocol servers that give AI assistants and agents access to tools and data. Cortex Cloud discovers MCP servers configured in repository configuration files, in pipeline files, and on developer workstations through Cortex CLI, and classifies each one by how it runs, **remote MCP servers, Docker MCP servers** and **local MCP sservers.** For more information including discovery sources, risk factors, and MCP issues, see mcp-servers

## Tool status

Tools are categorized by status: **Approved**, **Pending**, or **Rejected** (but still in use). When initially detected, tools are assigned a **Pending** status by default, requiring further action to change the status to **Approved** or **Rejected**. **Rejected** does not mean the tool is not in use. It allows application security practitioners and DevOpsSec personnel to search for and remove these tools as needed. For MCP servers, the status also drives issue creation: a Rejected MCP server that is still configured raises a Critical issue, and a Pending MCP server raises a Low issue.

You can modify the tool status by right-clicking on a tool in both Supply Chain Tool and Supply Chain Catalog inventories:

* In the inventory table, **right-click on a tool** → **Change Status** → **select a status**
* From the **Overview** tab on the Supply Chain side-panel.
  * Initial selection: Select a status from the available options
  * When modifying a previous selection: Select **Edit** → **select a status**

For information about changing a tool status, refer to [Overview](#UUID-1f6447d5-765b-b3b6-a766-e24bf6ddd5ce_section-idm23482364300859)

## Understand the inventories

* Use **Supply Chain Tools** to view and manage tools detected in your environment, review usage, and prioritize remediation
* Use the **Supply Chain Catalog** to cross-reference detected tools against Cortex Cloud-supported ones, identify coverage gaps, and evaluate risk before integrating new tools or replacing existing ones
* For **MCP servers**, the catalog lists well-known servers. An MCP server that the catalog does not recognize, such as an internally built server or a fork, appears only in **Supply Chain Tools**, with the risk factor **Not in Cortex Cloud catalog**, and starts as **Pending**. When discovery matches an MCP server to a catalog entry, both inventories show one tool with one status, so a decision made in either inventory applies in both.

> **Note:** ### Note
>
> **Note:** Although attributes are identical across inventories, their values for the same tool can differ, most commonly in **Risk Factors** and **Type**. This is because the inventory reflects your live environment, which may include different versions or configurations than the catalog—for example, a package may not have been upgraded or may be deployed differently.

## Active tools

The **Active tools** (Customer's environment) provides detailed information about individual tools, including deployments, areas of non-use, and functionality detected in your SDLC. This data allows you to assess tool usage, coverage, and potential security risks.

## Use cases

* **Tool visibility:** Gain visibility into all tools used across CI/CD pipelines and VCSs
* **Third-party tools:** Discover and monitor all external tools (webhooks, executables, apps, plugins) integrated into your CI/CD pipelines and VCSs
* **AI tool governance**: Discover the MCP servers that developers configure in repositories, pipelines, and IDEs, see where each one runs, and approve or reject each server
* **Detailed tool insights:** Access detailed information on each tool (creator, risk factors such as deprecation or low usage, usage evidence, first seen date, category) to evaluate approval status and assess risk
* **Rejected tool monitoring:** Manage tool approval status by approving or rejecting tools found in pipelines/VCSs, identifying non-compliant usage
* **Usage:** View tool usage indicators by category across pipelines/VCSs for management reporting internal as well as external usage

## Next steps

* supply-chain-tools
* supply-chain-catalog
* mcp-servers
