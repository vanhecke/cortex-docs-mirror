# GitHub Enterprise (On-Prem)

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Onboard version control systems > GitHub Enterprise (On-Prem)
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/onboard-version-control-systems/github-enterprise-on-prem
Products: cortex-cloud, appsec
Summary: Scan GitHub Enterprise (On-Prem) repositories for secrets, IaC misconfigurations, vulnerabilities, and license issues.
Integrate Cortex Cloud Application Security with your GitHub Enterprise (On-Prem) version control system (VCS) to enable security scans for exposed secrets, infrastructure-as-code (IaC) misconfigurations, vulnerabilities, package operational risks, and license compliance issues in your repositories. This integration allows you to analyze, prioritize, and resolve detected issues efficiently.

You can also optionally ingest open GitHub Advanced Security (GHAS) alerts, Dependabot and code scanning, during onboarding. For details, refer to Reference D: GitHub Advanced Security ingestion.

## Architecture and connectivity

Whether you need a Transporter depends on your GitHub Enterprise on-prem accessibility. If your instance is hosted on a private domain, a direct connection fails because Cortex Cloud cannot reach the on-premises host.

To solve this, the Transporter over Broker VM bridges the connection by:

* **Living inside your network** as an applet on the Broker VM
* **Initiating an outbound WebSocket connection** to the cloud, meaning no inbound firewall rules or direct IP access are needed
* **Proxying requests** from the cloud to internal resources, allowing Cortex Cloud to perform secure code scanning without exposing your internal network to the public cloud

## Connection guidelines

* **Private domains (isolated environments)**: Always use a Transporter. Make sure the Transporter has an AppSec applet enabled so it appears in the onboarding wizard. An egress rule is not required
* **Public domains (internet-accessible)**: If your GitHub Enterprise on-prem instance is already internet-accessible or managed via existing connectivity solutions (such as a VPN or network peering), a Transporter is not needed. An egress rule is required

For more information, see [Transporter over Broker VM](../transporter-over-broker-vm.md).

### Learn more

* [Onboard GitHub Enterprise (On-Prem)](github-enterprise-on-prem/onboard-github-enterprise-on-prem.md)
* [Reference A: GitHub Enterprise OAuth scopes](github-enterprise-on-prem/reference-a-github-enterprise-oauth-scopes.md)
* [Reference B: Egress proxy IP addresses](github-enterprise-on-prem/reference-b-egress-proxy-ip-addresses.md)
* [Reference C: GitHub Enterprise subscribed events](github-enterprise-on-prem/reference-c-github-enterprise-subscribed-events.md)
* reference-d-github-advanced-security-ingestion
