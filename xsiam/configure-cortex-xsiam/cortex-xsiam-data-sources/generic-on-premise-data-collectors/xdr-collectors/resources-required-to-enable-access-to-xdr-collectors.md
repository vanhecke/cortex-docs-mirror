---
description: Review required XDR collector access resources for Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Resources required to enable access to XDR collectors

To enable access to XDR Collector components, you must allow access to various Palo Alto Networks resources. For full details, see [Enable access to required PANW resources](../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources).

Data Residency & Transmission:

* Data at Rest: All customer data at rest is stored strictly within your selected deployment region.
* Standard Deployments: By default, connection endpoints utilize global edge acceleration (Global Load Balancing) to optimize connection performance and volumetric DDoS resilience, with traffic fully encrypted in transit to the deployment region.
* Regional Only Compliance Deployments: For organizations with strict local regulatory requirements mandating that network traffic and TLS termination remain strictly within national borders, dedicated Regional Load Balancer endpoints are available upon request. When configured with regional endpoints, all data transmission and TLS handshakes terminate strictly within the specified cloud region.

Before configuring your firewall, review these guidelines:

* Palo Alto Networks App-IDs (firewall policy): If you are using a Palo Alto Networks Firewall, you can simplify your configuration by using App-IDs. If you add the specific App-IDs (for example, `cortex-xdr`, `traps-management-service`) to your firewall security policy, you do not need to allow specific IP addresses listed below manually
* App-ID limitations: A dash (—) indicates there is no App-ID coverage for a specific resource. For these rows, you must configure your firewall to allow access based on the IP address and port.
* Rule direction: Enable access from the Cortex XDR Agent to the tenant (outbound); this traffic does not need to be bidirectional.
* Google Cloud Platform (GCP): For resources listing IP ranges in GCP, go to the official JSON feeds for the specific IP addresses required for your deployment:
  * Global subnets: [https://www.gstatic.com/ipranges/goog.json](https://www.gstatic.com/ipranges/goog.json)
  * Regional ranges: [https://www.gstatic.com/ipranges/cloud.json](https://www.gstatic.com/ipranges/cloud.json)
* SSL decryption: If you use SSL decryption and experience difficulty connecting the Cortex XDR agent to the server, we recommend that you add the FQDNs required for access to your SSL Decryption Exclusion list in Device → Certificate Management → **SSL Decryption Exclusion**.

{% hint style="info" %}
_**`<tenant-name>`**_ refers to the selected subdomain of your Cortex XSIAM tenant, and _**`<region>`**_ is the region in which your tenant is deployed. For more information, see [Cortex XSIAM supported regions](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/cortex-xsiam-supported-regions).
{% endhint %}

The following table shows the required resources by region.

| FQDN                                                                                                                                                                                                                | IP addresses and port                                                                                                                                                                                                                             | App-ID coverage            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| `<xsiam-tenant>.xdr.<region>.paloaltonetworks.com` Used to connect to Cortex XSIAM.                                                                                                                                 | <p>IP address by region:</p><p>For the latest supported regions, see <a href="../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources">Enable access to required PANW resources</a>.</p> | `cortex-xdr`               |
| `distributions.traps.paloaltonetworks.com` Used for the first request in registration flow where the agent passes the distribution id and obtains the `ch-<xsiam-tenant>.traps.paloaltonetworks.com` of its tenant. | <ul><li>IP address: 35.223.6.69</li><li>Port: 443</li></ul>                                                                                                                                                                                       | `traps-management-service` |
| `panw-xdr-installers-prod-us.storage.googleapis.com` Used to download installers for upgrade actions from the server.This storage bucket is used for all regions.                                                   | <ul><li>IP ranges in GCP</li><li>Port: 443</li></ul>                                                                                                                                                                                              | `cortex-xdr`               |
| `global-content-profiles-policy.storage.googleapis.com` Used to download content updates.                                                                                                                           | <ul><li>IP ranges in GCP</li><li>Port: 443</li></ul>                                                                                                                                                                                              | `cortex-xdr`               |
| `ch-<xsiam-tenant>.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.                                  | IP address by region. For the latest supported regions, see [Enable access to required PANW resources](../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources).                         | `traps-management-service` |
| `api-<xsiam-tenant>.xdr.<region>.paloaltonetworks.com` Used for API requests and responses.                                                                                                                         | IP address by region. For the latest supported regions, see [Enable access to required PANW resources](../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources).                         | -                          |

#### Log forwarding to a syslog receiver

See [Integrate a syslog receiver](../../../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-external-applications-for-forwarding/integrate-a-syslog-receiver) for information about log forwarding IP addresses per region for syslog receivers.

### FedRAMP and US Federal required resources

The following table lists the required resources for Federal (United States - Government).

| FQDN                                                                                                                                                                                                                         | IP addresses and port                                           | App-ID coverage            | Required for XDR Collectors |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | -------------------------- | --------------------------- |
| `distributions-prod-fed.traps.paloaltonetworks.com` Used for the first request in registration flow where the agent passes the distribution ID and obtains the `ch-<xsiam-tenant>.traps.paloaltonetworks.com` of its tenant. | <ul><li>IP address: 104.198.132.24</li><li>Port: 443</li></ul>  | `traps-management-service` |                             |
| `panw-xdr-installers-prod-fr.storage.googleapis.com` Used to download installers for upgrade actions from the server.                                                                                                        | <ul><li>IP ranges in GCP</li><li>Port: 443</li></ul>            | `cortex-xdr`               |                             |
| `global-content-profiles-policy-prod-fr.storage.googleapis.com` Used to download content updates.                                                                                                                            | <ul><li>IP ranges in GCP</li><li>Port: 443</li></ul>            | `cortex-xdr`               |                             |
| `ch-<xsiam-tenant>.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.                                           | <ul><li>IP address: 130.211.195.231</li><li>Port: 443</li></ul> | `traps-management-service` |                             |
| `api-<xsiam-tenant>.xdr.federal.paloaltonetworks.com` Used for API requests and responses.                                                                                                                                   | <ul><li>IP address: 130.211.195.231</li><li>Port: 443</li></ul> | -                          |                             |

#### Log forwarding to a syslog receiver

See [Integrate a syslog receiver](../../../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-external-applications-for-forwarding/integrate-a-syslog-receiver) for information about log forwarding IP addresses per region for syslog receivers.
