---
description: >-
  Manage software supply chain assets like VCS organizations, code identities,
  and CI/CD pipelines to gain deep visibility and remediate risks directly.
tags:
  - cortex-cloud
  - appsec
---

# Supply Chain assets

Software supply chain assets are the foundational systems, components, tools, and identities used to construct and deliver your software artifacts. Maintaining a comprehensive inventory of these assets is critical for understanding your environment and securing the SDLC.

The supply chain asset inventory includes:

* [**Collaborators**](supply-chain-assets/vcs-collaborators-as-assets): The human and non-human code identities that have access to and interact with your development systems.
* [**VCS organizations**](supply-chain-assets/vcs-organization-assets)**,** [**repositories**](supply-chain-assets/repository-as-an-asset)**, and** [**technologies**](supply-chain-assets/technologies-as-assets): The top-level structures within version control platforms and the specific repositories containing your code. This includes technologies used within repositories, such as Python infrastructure and configuration files, including Dockerfiles and Terraform, and package managers, including package.json and go.mod.
* [**CI/CD instances**](supply-chain-assets/cicd-instance-as-an-asset) **and** [**pipelines**](supply-chain-assets/cicd-pipeline-as-an-asset): The infrastructure and automated workflows that build, test, and deploy your software.
* [**Software packages**](supply-chain-assets/software-packages-as-assets): The open-source dependencies and third-party libraries ingested into your application code.
* [**Supply chain tools**](supply-chain-assets/tools-as-an-asset): The CI/CD pipeline tools, VCS applications and [MCP servers](supply-chain-assets/tools-as-an-asset/mcp-servers) integrated into your environment. This inventory provides a centralized location to manage third-party integrations, review usage evidence, and assess risks, including creator and category details. Filter tools by status, such as approved, rejected, or uncategorized, to ensure policy adherence and prioritize remediation.

Comprehensive visibility into these assets allows you to accurately map your entire software development environment. Additionally, these inventories display the specific risks identified through supply chain security scans, enabling you to investigate and remediate vulnerabilities, pipeline risks, and misconfigurations directly from the dedicated asset views.

### View assets

* [VCS organization assets](supply-chain-assets/vcs-organization-assets)
* [VCS collaborators as assets](supply-chain-assets/vcs-collaborators-as-assets)
* [Contributors as assets](supply-chain-assets/contributors-as-assets)
* [Repository as an asset](supply-chain-assets/repository-as-an-asset)
* [Technologies as assets](supply-chain-assets/technologies-as-assets)
* [Software packages as assets](supply-chain-assets/software-packages-as-assets)
* [CI/CD instance as an asset](supply-chain-assets/cicd-instance-as-an-asset)
* [CI/CD pipeline as an asset](supply-chain-assets/cicd-pipeline-as-an-asset)
* [Tools as an asset](supply-chain-assets/tools-as-an-asset)
