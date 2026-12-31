# Outpost networking options
> Compare the Outpost networking options for a custom outpost: Default, Custom to bring your own network (BYON), and Egress routing off. Learn how each option affects outbound access and region selectio
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts/outpost-networking-options, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts/outpost-networking-options, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts/outpost-networking-options, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts/outpost-networking-options, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts/outpost-networking-options

The **Outpost networking** setting defines how a custom outpost's scanner VMs reach the internet for scanning. You choose the option on the Global Settings page of the Create Outpost wizard. The option you choose also defines what you enter on the Regional Settings page.

| Option | Who provides the network | Outbound internet access | How you select regions |
|---|---|---|---|
| **Default** | Cortex | Through an egress proxy that Cortex manages | Select regions from a list |
| **Custom** | You | Through your NAT gateway, or through your own forward proxy | Add a card for each region, with your network resource IDs |
| **Egress routing off** | Cortex | None | Select regions from a list |

## Default

With **Default**, scanner VMs reach the internet through an egress proxy that Cortex manages. No networking setup is required. Networking works the same way as in a standard outpost.

On the Regional Settings page, you select the regions for the outpost from a list.

## Custom

Set **Outpost networking** to **Custom** to bring your own network (BYON). You provide the VPC or virtual network, subnets, and, optionally, a proxy. Cortex deploys the outpost's resources into your network, and creates everything else.

With custom networking, you choose how the scanner VMs reach the internet:

* **Direct access through your NAT gateway:** Leave **Outbound proxy** off. Your route tables and security groups must allow outbound HTTPS (port 443) to `*.cortex.paloaltonetworks.com` and to cloud storage endpoints.
* **Through your own forward proxy:** Turn on **Outbound proxy**, and enter the **Proxy address** and **Proxy port**. (AWS) The proxy address must use an IPv4 address. You can also configure the following options:
  * **Requires authentication:** Your proxy requires a username and password. Cortex does not store them. You provide them when you deploy the template.
  * **SSL/TLS inspection:** Your proxy inspects TLS traffic. You provide the **CA Certificate (Server)** that the scanner VMs must trust, in PEM format.

On the Regional Settings page, you add a card for each region and enter the IDs of your network resources in that region. The fields depend on your CSP.

Before you choose **Custom**, review [Custom networking (BYON)](../custom-networking-byon.md) and complete the [custom networking prerequisites](../custom-networking-byon/custom-networking-prerequisites.md).

## Egress routing off

With **Egress routing off**, scanner VMs have no outbound internet access. Cortex creates the network, and you select the regions for the outpost from a list on the Regional Settings page.

**Warning:**
**Important:** With **Egress routing off**, the following Cortex capabilities do not work in this outpost:

* **Vulnerability feeds:** CVE and advisory data cannot be downloaded. Scanners run with the last cached data.
* **Public registry scanning:** Docker Hub, GHCR, Quay, MCR, and other public registries cannot be reached.
* **SaaS DSPM sources:** Managed database connectors that require outbound access to SaaS endpoints do not run.
* **Threat intelligence:** ATI feeds and IOC enrichment are not updated.

(GCP) With **Egress routing off**, the outpost keeps Private Google Access, so scanner VMs can still reach Google APIs.

## What's next?

To see which resources Cortex creates for each option, see [What Cortex creates in a custom outpost](what-cortex-creates-in-a-custom-outpost.md).
