---
description: The repository as the origin of your software supply chain.
tags:
  - cortex-cloud
  - appsec
---

# Repository as an asset

Every repository connected through a Version Control System (VCS) integration (GitHub, GitLab, Bitbucket, or Azure DevOps) is an asset in the software supply chain. The repository is the origin of the supply chain: it declares the open-source packages, Infrastructure-as-Code resources, and CI/CD pipelines that produce container images and cloud resources, and it is where MCP configuration files are discovered for Supply Chain Tools.

For supply chain investigations, repository assets connect directly to the following supply chain assets:

* [software-packages-as-assets](../../../code-security/code-security-assets/software-packages-as-assets "mention")
* [cicd-pipeline-as-an-asset](cicd-pipeline-as-an-asset "mention")
* [vcs-organization-assets](vcs-organization-assets "mention")
* [tools-as-an-asset](tools-as-an-asset "mention")

**Note : T**he complete repository asset documentation, including the inventory, side panel investigation, asset attributes reference, and repository API, is maintained under **Application Security Posture Management**. See [repository-as-an-asset](../../../application-security-posture-management-aspm/repository-as-an-asset "mention").
