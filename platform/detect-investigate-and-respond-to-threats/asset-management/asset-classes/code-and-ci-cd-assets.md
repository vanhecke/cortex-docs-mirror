# Code and Supply Chain Security assets
> View code and supply chain security assets in Cortex.
Applies to: XSIAM XDR
src: cortex-xsiam/detect-investigate-and-respond-to-threats/asset-management/asset-classes/code-and-ci-cd-assets, cortex-xdr/detect-investigate-and-respond-to-threats/asset-management/asset-classes/code-and-ci-cd-assets

[only XDR]

**Code and Supply Chain Security assets**

[/only]

The Code asset class provides visibility into your Software Development Lifecycle (SDLC), helping you identify and mitigate risks introduced during the build and deployment processes.

## Code and Supply Chain Security categories

The inventory tracks several distinct asset categories to help secure your software supply chain. You can view an aggregated summary of All Code Assets, or filter by the following specific categories:

[only XSIAM]

* [IaC Resources](../../../code-security/code-security-assets/infrastructure-as-code-iac-resources-as-assets.md)**:** Tracks Infrastructure-as-Code resources to manage misconfigurations and ensure compliance with security standards.
* [Repositories](../../../application-security-posture-management-aspm/repository-as-an-asset.md)**:** Tracks version control repositories (e.g., GitHub, GitLab) where source code is hosted.
* [VCS Organizations](../../../software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/vcs-organization-assets.md)**:** The top-level structures within VCS platforms that contain your repositories, code, and configurations.
* [CI/CD Pipelines](../../../software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/cicd-pipeline-as-an-asset.md)**:** Tracks the automated workflows that build, test, and deploy your software.
* [CI/CD Instances](../../../software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/cicd-instance-as-an-asset.md)**:** Tracks the pipeline tool instances (like Jenkins or GitHub Actions) that execute your automated workflows.
* [Software Packages](../../../software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/software-packages-as-assets.md)**:** Tracks open-source software packages to manage vulnerabilities (CVEs), package operational risks, and license misconfigurations.

[/only]

[only XDR]

* [**IaC Resources**](../../../code-security/code-security-assets/infrastructure-as-code-iac-resources-as-assets.md): Tracks Infrastructure-as-Code resources to manage misconfigurations and ensure compliance with security standards.
* [**Repositories**](../../../software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/repository-as-an-asset.md): Tracks version control repositories (e.g., GitHub, GitLab) where source code is hosted.
* [**VCS Organizations**](../../../software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/vcs-organization-assets.md): The top-level structures within VCS platforms that contain your repositories, code, and configurations.
* [**Supply Chain Security Pipelines**](../../../software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/cicd-pipeline-as-an-asset.md): Tracks the automated workflows that build, test, and deploy your software.
* [**Supply Chain Security Instances**](../../../software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/cicd-instance-as-an-asset.md): Tracks the pipeline tool instances (like Jenkins or GitHub Actions) that execute your automated workflows.
* [**Software Packages**](../../../software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/software-packages-as-assets.md): Tracks open-source software packages to manage vulnerabilities (CVEs), package operational risks, and license misconfigurations.

[/only]

## Code to cloud traceability

A key feature of code security assets is the code to cloud tab available on asset side cards. Code to cloud context is a correlation engine that maps the full lineage of assets across the SDLC. By deterministically connecting repositories, pipelines, images, and runtime resources (including VMs and IaC-defined infrastructure) back to their originating code, it provides end-to-end bidirectional traceability. This allows analysts to trace runtime issues back to the specific line of code, developer, or pipeline that introduced them.

[only XDR]

For information on Code-to-Cloud, refer to [Code-to-Cloud](../../../code-to-cloud/code-to-cloud.md)

[/only]

## Code security issue visibility

[only XSIAM]

Code Security issues are organized into dedicated issue tables based on the scanner type (such as Secrets, SCA, CI/CD Risks, and IaC misconfigurations). However, these dedicated tables are filtered to only display issues generated from findings detected during periodic scans. If you need to view issues detected during pull request (PR) or continuous integration (CI) scans, you must navigate to the Issues page, which unifies all issues regardless of their detection source.

[/only]

[only XDR]

Code Security issues are organized into dedicated issue tables based on the scanner type (such as Secrets, SCA, Supply Chain Security Risks, and IaC misconfigurations). However, these dedicated tables are filtered to only display issues generated from findings detected during periodic scans. If you need to view issues detected during pull request (PR) or continuous integration (CI) scans, you must navigate to the Issues page, which unifies all issues regardless of their detection source.

For more information on Code issues, rerfer to [Code Security scanners](../../../code-security/code-security-scanners.md).

[/only]
