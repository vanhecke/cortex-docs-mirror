# Reference C: Collaborator asset types

Path: Cortex Cloud Application Security > Software supply chain security > Visibililty and inventory > Supply Chain assets > Contributors as assets > References > Reference C: Collaborator asset types
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/contributors-as-assets/references/reference-c-collaborator-asset-types
Products: cortex-cloud, appsec
Summary: Collaborator asset types for each VCS provider.
Each VCS provider has its own collaborator asset type.

| Provider | Asset type ID |
| --- | --- |
| GitHub | `GITHUB_USER` |
| GitHub Enterprise | `GITHUB_ENTERPRISE_USER` |
| GitLab | `GITLAB_USER` |
| GitLab Self-Managed | `GITLAB_SELF_MANAGED_USER` |
| Azure Repos | `AZURE_REPOS_USER` |
| Bitbucket | `BITBUCKET_USER` |
| Bitbucket Data Center | `BITBUCKET_DATACENTER_USER` |

Saved queries and views that filter on `VCS_COLLABORATOR` return nothing once those records age out. Replace it with the seven provider type IDs. When creating a policy, select every provider type you want to cover.
