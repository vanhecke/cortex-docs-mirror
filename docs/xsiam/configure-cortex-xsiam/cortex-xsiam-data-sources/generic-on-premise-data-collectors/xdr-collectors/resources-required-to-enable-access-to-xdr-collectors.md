# Resources required to enable access to XDR collectors

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Generic on-premise data collectors > XDR Collectors > Resources required to enable access to XDR collectors
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/xdr-collectors/resources-required-to-enable-access-to-xdr-collectors
Products: cortex-xsiam
Summary: Review required XDR collector access resources for Cortex XSIAM.
To enable access to XDR Collector components, you must allow access to various Palo Alto Networks resources. For full details, see [Enable access to required PANW resources](../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources.md).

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

> **Note:** _**`<tenant-name>`**_ refers to the selected subdomain of your Cortex XSIAM tenant, and _**`<region>`**_ is the region in which your tenant is deployed. For more information, see [Cortex XSIAM supported regions](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/cortex-xsiam-supported-regions).

The following table shows the required resources by region.

- `<xsiam-tenant>.xdr.<region>.paloaltonetworks.com` Used to connect to Cortex XSIAM.: IP address by region:
For the latest supported regions, see [Enable access to required PANW resources](../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources.md). — `cortex-xdr`
- `distributions.traps.paloaltonetworks.com` Used for the first request in registration flow where the agent passes the distribution id and obtains the `ch-<xsiam-tenant>.traps.paloaltonetworks.com` of its tenant.: IP address: 35.223.6.69
- `distributions.traps.paloaltonetworks.com` Used for the first request in registration flow where the agent passes the distribution id and obtains the `ch-<xsiam-tenant>.traps.paloaltonetworks.com` of its tenant.: Port: 443
- `panw-xdr-installers-prod-us.storage.googleapis.com` Used to download installers for upgrade actions from the server.This storage bucket is used for all regions.: IP ranges in GCP
- `panw-xdr-installers-prod-us.storage.googleapis.com` Used to download installers for upgrade actions from the server.This storage bucket is used for all regions.: Port: 443
- `global-content-profiles-policy.storage.googleapis.com` Used to download content updates.: IP ranges in GCP
- `global-content-profiles-policy.storage.googleapis.com` Used to download content updates.: Port: 443
- `ch-<xsiam-tenant>.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: IP address by region. For the latest supported regions, see [Enable access to required PANW resources](../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources.md). — `traps-management-service`
- `api-<xsiam-tenant>.xdr.<region>.paloaltonetworks.com` Used for API requests and responses.: IP address by region. For the latest supported regions, see [Enable access to required PANW resources](../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources.md). — -

#### Log forwarding to a syslog receiver

See [Integrate a syslog receiver](../../../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-external-applications-for-forwarding/integrate-a-syslog-receiver.md) for information about log forwarding IP addresses per region for syslog receivers.

### FedRAMP and US Federal required resources

The following table lists the required resources for Federal (United States - Government).

- `distributions-prod-fed.traps.paloaltonetworks.com` Used for the first request in registration flow where the agent passes the distribution ID and obtains the `ch-<xsiam-tenant>.traps.paloaltonetworks.com` of its tenant.: IP address: 104.198.132.24
- `distributions-prod-fed.traps.paloaltonetworks.com` Used for the first request in registration flow where the agent passes the distribution ID and obtains the `ch-<xsiam-tenant>.traps.paloaltonetworks.com` of its tenant.: Port: 443
- `panw-xdr-installers-prod-fr.storage.googleapis.com` Used to download installers for upgrade actions from the server.: IP ranges in GCP
- `panw-xdr-installers-prod-fr.storage.googleapis.com` Used to download installers for upgrade actions from the server.: Port: 443
- `global-content-profiles-policy-prod-fr.storage.googleapis.com` Used to download content updates.: IP ranges in GCP
- `global-content-profiles-policy-prod-fr.storage.googleapis.com` Used to download content updates.: Port: 443
- `ch-<xsiam-tenant>.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: IP address: 130.211.195.231
- `ch-<xsiam-tenant>.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: Port: 443
- `api-<xsiam-tenant>.xdr.federal.paloaltonetworks.com` Used for API requests and responses.: IP address: 130.211.195.231
- `api-<xsiam-tenant>.xdr.federal.paloaltonetworks.com` Used for API requests and responses.: Port: 443

#### Log forwarding to a syslog receiver

See [Integrate a syslog receiver](../../../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-external-applications-for-forwarding/integrate-a-syslog-receiver.md) for information about log forwarding IP addresses per region for syslog receivers.
