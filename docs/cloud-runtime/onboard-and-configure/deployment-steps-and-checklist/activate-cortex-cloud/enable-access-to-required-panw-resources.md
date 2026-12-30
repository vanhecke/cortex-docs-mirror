# Enable access to required PANW resources

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Activate Cortex Cloud > Enable access to required PANW resources
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/activate-cortex-cloud/enable-access-to-required-panw-resources
Products: cortex-cloud-runtime, cortex-cloud
Summary: Configure firewall access to required Cortex Cloud resources, FQDNs, IP addresses, ports, and App-IDs.
After you receive your account details, enable and verify access to Cortex Cloud communication servers, storage buckets, and various resources in your firewall configuration. Some of the IP addresses required for access are registered in the United States. As a result, some GeoIP databases do not correctly pinpoint the location where IP addresses are used.

Data Residency & Transmission:

* Data at Rest: All customer data at rest is stored strictly within your selected deployment region.
* Standard Deployments: By default, connection endpoints utilize global edge acceleration (Global Load Balancing) to optimize connection performance and volumetric DDoS resilience, with traffic fully encrypted in transit to the deployment region.
* Regional Only Compliance Deployments: For organizations with strict local regulatory requirements mandating that network traffic and TLS termination remain strictly within national borders, dedicated Regional Load Balancer endpoints are available upon request. When configured with regional endpoints, all data transmission and TLS handshakes terminate strictly within the specified cloud region.

Before configuring your firewall, review these guidelines:

* Palo Alto Networks App-IDs (firewall policy): If you are using a Palo Alto Networks Firewall, you can simplify your configuration by using App-IDs. If you add the specific App-IDs (for example, `cortex-xdr`, `traps-management-service`) to your firewall security policy, you do not need to allow specific IP addresses listed below manually
* App-ID limitations: A dash (—) indicates there is no App-ID coverage for a specific resource. For these rows, you must configure your firewall to allow access based on the IP address and port.
* Rule direction: Enable access from the Cortex XDR Agent to the tenant (outbound); this traffic does not need to be bidirectional.
* Google Cloud Platform (GCP): For resources listing IP ranges in the GCP, go to the official JSON feeds for the specific IP addresses required for your deployment:
  * Global subnets: [https://www.gstatic.com/ipranges/goog.json](https://www.gstatic.com/ipranges/goog.json)
  * Regional ranges: [https://www.gstatic.com/ipranges/cloud.json](https://www.gstatic.com/ipranges/cloud.json)
* SSL decryption: If you use SSL decryption and experience difficulty connecting the Cortex XDR agent to the server, we recommend that you add the FQDNs required for access to your SSL Decryption Exclusion list in Device → Certificate Management → **SSL Decryption Exclusion**.

> **Note:** ### Note
>
> **Note:** _**`<tenant-name>`**_ refers to the selected subdomain of your Cortex Cloud tenant, and _**`<region>`**_ is the region in which your tenant is deployed. For more information, see [Cortex Cloud supported regions](cortex-cloud-supported-regions.md).

The following table lists the required resources by region, including FQDNs, IP addresses, ports, and App-ID coverage for your deployment:


## Parts

- [Part 2](enable-access-to-required-panw-resources--02-part-2.md)
- [Part 3](enable-access-to-required-panw-resources--03-part-3.md)
