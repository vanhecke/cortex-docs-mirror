# Bitbucket Data Center

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Onboard version control systems > Bitbucket Data Center
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/onboard-version-control-systems/bitbucket-data-center
Products: cortex-cloud, appsec
Summary: Scan Bitbucket Data Center repositories for secrets, IaC misconfigurations, vulnerabilities, and license issues.
Integrate Cortex Cloud Application Security with your Bitbucket Data Center version control system (VCS) to enable security scans for exposed secrets, infrastructure-as-code (IaC) misconfigurations, vulnerabilities, package operational risks, and license compliance issues in your repositories. This integration allows you to analyze, prioritize, and resolve detected issues efficiently.

## Architecture and connectivity

Whether you need a Transporter depends on your Bitbucket Data Center's accessibility. If your instance is hosted on a private domain, a direct connection fails because Cortex Cloud cannot reach the on-premises host.

To solve this, the Transporter over Broker VM bridges the connection by:

* **Living inside your network** as an applet on the Broker VM
* **Initiating an outbound WebSocket connection** to the cloud, meaning no inbound firewall rules or direct IP access are needed
* **Proxying requests** from the cloud to internal resources, allowing Cortex Cloud to perform secure code scanning without exposing your internal network to the public cloud

### Connection guidelines

* **Private domains (isolated environments)**: Always use a Transporter. Make sure the Transporter has an AppSec applet enabled so it appears in the onboarding wizard. An egress rule is not required
* **Public domains (internet-accessible)**: If your Bitbucket Data Center instance is already internet-accessible or managed via existing connectivity solutions (such as a VPN or network peering), a Transporter is not needed. An egress rule is required

For more information on Transporter, refer to [Transporter over Broker VM](../transporter-over-broker-vm.md).

## Supported versions

This integration supports Bitbucket Data Center and Data Center Server **versions 8 and later**.

### Learn more

* [Onboard Bitbucket Data Center](bitbucket-data-center/onboard-bitbucket-data-center.md)
* [Reference A: Create a Bitbucket Data Center PAT](bitbucket-data-center/reference-a-create-a-bitbucket-data-center-pat.md)
* [Reference B: Rotate Bitbucket Data Center tokens](bitbucket-data-center/reference-b-rotate-bitbucket-data-center-tokens.md)
* [Reference C: Bitbucket Data Center events](bitbucket-data-center/reference-c-bitbucket-data-center-events.md)
