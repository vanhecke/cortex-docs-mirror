# Repository as an asset
> The repository as the origin of your software supply chain.
Applies to: APPSEC
Other versions: APPSEC `../../../application-security-posture-management-aspm/repository-as-an-asset.md`
src: application-security/software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/repository-as-an-asset

Every repository connected through a Version Control System (VCS) integration (GitHub, GitLab, Bitbucket, or Azure DevOps) is an asset in the software supply chain. The repository is the origin of the supply chain: it declares the open-source packages, Infrastructure-as-Code resources, and CI/CD pipelines that produce container images and cloud resources, and it is where MCP configuration files are discovered for Supply Chain Tools.

For supply chain investigations, repository assets connect directly to the following supply chain assets:

* [software-packages-as-assets](../../../code-security/code-security-assets/software-packages-as-assets.md)
* [cicd-pipeline-as-an-asset](cicd-pipeline-as-an-asset.md)
* [vcs-organization-assets](vcs-organization-assets.md)
* [tools-as-an-asset](tools-as-an-asset.md)

**Note : T**he complete repository asset documentation, including the inventory, side panel investigation, asset attributes reference, and repository API, is maintained under **Application Security Posture Management**. See [repository-as-an-asset](../../../application-security-posture-management-aspm/repository-as-an-asset.md).
