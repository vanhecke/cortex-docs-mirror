# Maintain your network after deployment

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Custom networking (BYON) > Maintain your network after deployment
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-networking-byon/maintain-your-network-after-deployment
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-networking-byon/maintain-your-network-after-deployment
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-networking-byon/maintain-your-network-after-deployment
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-networking-byon/maintain-your-network-after-deployment
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-networking-byon/maintain-your-network-after-deployment
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam, data-ingestion, onboarding
Summary: For custom outposts with custom networking (BYON): learn which network resources you own after deployment, and how to coordinate outpost upgrades with your network team.

When the outpost status is **Connected**, the deployment is complete, but your responsibility for the network continues for the life of the outpost. This topic describes what you own, how to coordinate outpost upgrades with your network team, and why you review the outbound requirements at every upgrade.

> **Note:** **Note:** This topic applies only to custom outposts where **Outpost networking** is set to **Custom**. If you chose **Default** or **Egress routing off**, skip this topic.

## Own the network for the life of the outpost

With custom networking, you run the network layer around the outpost. After the deployment completes, Cortex XSIAM cannot add, remove, or change any network resource in your account, subscription, or project. You continue to own the following resources and controls for as long as the outpost exists:

* **The VPC or virtual network and its subnets:** You make any change to CIDR ranges, route tables, or peering that affects the scanner subnet.
* **All subnet-level security:** Security groups (AWS), network security groups (Azure), and firewall rules (GCP). Cortex XSIAM does not attach or manage a network security group on your subnet.
* **Outbound connectivity:** The NAT gateway, route to the internet, or outbound proxy that carries the scanner's traffic. If your outbound path breaks, scans fail without an error until you fix it.
* **The outbound proxy, if you use one:** Its uptime, its allow-list, the rotation of its CA certificate, and its authentication credentials.
* **The Terraform runner identity and its permissions:** If you deploy with Terraform, both must stay in place for the life of the outpost, because you apply upgrades by running `terraform apply` again as the same identity.

You provide the network identifiers, and Cortex XSIAM uses them. In most cases, Cortex XSIAM does not change what you provided. Any drift between your network and what the outpost expects must be fixed on your side.

## Coordinate upgrades with your network team

Outpost upgrades can require changes to your network. Cortex XSIAM does not manage your network, so if an upgrade adds a scanning capability that needs new outbound destinations or ports, Cortex XSIAM cannot add them for you. Treat every outpost upgrade as a change that you coordinate with your network team:

* **Keep the deployment identity in place:** Some upgrades require you to run `terraform apply` again. If the Terraform runner identity was rotated, or its permissions were reduced since the first deployment, restore them before you start the upgrade.
* **Expect new outbound destinations:** An upgrade can add outbound destinations that the scanner needs to reach. If your security group, network security group, firewall, or proxy allow-list blocks them, the new capabilities fail without an error until you allow them.
* **Plan the network change with the upgrade:** Notify your network team when an outpost upgrade is scheduled. Give them the current allow-list reference, and ask them to hold restrictive network policy changes until the upgrade is verified.

## Review the outbound requirements at every upgrade

Check the [Outbound allow-list reference](outbound-allow-list-reference.md) each time you upgrade the outpost. Add any new destinations to your security group, network security group, firewall, or proxy allow-list before the upgraded scanner tries to reach them. If an upgrade needs a network change that you have not applied, scans can degrade or fail until you update your network.
