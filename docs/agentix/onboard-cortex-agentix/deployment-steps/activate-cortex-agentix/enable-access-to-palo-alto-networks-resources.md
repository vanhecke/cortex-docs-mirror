# Enable access to Palo Alto Networks resources

Path: Cortex AgentiX Documentation > Onboard Cortex AgentiX > Deployment steps > Activate Cortex AgentiX > Enable access to Palo Alto Networks resources
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/onboard-cortex-agentix/deployment-steps/activate-cortex-agentix/enable-access-to-palo-alto-networks-resources
Products: cortex-agentix
Summary: Depending on your network environment settings, you may need to enable network access to the Cortex AgentiX resources.
After you receive your account details, in your firewall configuration, enable and verify access to Cortex AgentiX communication servers, storage buckets, and various resources.

> **Note:** Some of the IP addresses required for access are registered in the United States. As a result, some GeoIP databases do not correctly pinpoint the location from which IP addresses are used.

Data Residency & Transmission:

* Data at Rest: All customer data at rest is stored strictly within your selected deployment region.
* Standard Deployments: By default, connection endpoints utilize global edge acceleration (Global Load Balancing) to optimize connection performance and volumetric DDoS resilience, with traffic fully encrypted in transit to the deployment region.
* Regional Only Compliance Deployments: For organizations with strict local regulatory requirements mandating that network traffic and TLS termination remain strictly within national borders, dedicated Regional Load Balancer endpoints are available upon request. When configured with regional endpoints, all data transmission and TLS handshakes terminate strictly within the specified cloud region.

For IP address ranges in Google Cloud Platform (GCP), view the following tables for IP address coverage for your deployment:

* [https://www.gstatic.com/ipranges/goog.json](https://www.gstatic.com/ipranges/goog.json): IP address subnet ranges
* [https://www.gstatic.com/ipranges/cloud.json](https://www.gstatic.com/ipranges/cloud.json): IP address ranges associated with your region

In your firewall configuration, enable the following resources:

| FQDN | Description |
| --- | --- |
| `\<agentix-tenant>.xdr.\<region>.paloaltonetworks.com` | Used to connect to Palo Alto Networks. For the relevant region and IP address, see the **IP Address to connect to Cortex AgentiX** column below. For example, if the region is US, use the 35.244.250.18 IP address. |
| `api-\<agentix-tenant>.xdr.\<region>.paloaltonetworks.com` | Used for API requests and responses and to connect to an engine. For the relevant region and IP address, see the **API/EDL IP Address** column below. For example, if the region is US, use the 35.222.81.194 IP address. |
| `ext-\<agentix-tenant>.xdr.\<region>.paloaltonetworks.com` | Used for EDL (long-running integrations). For the relevant region and IP address, see the **API/EDL IP Address** column below. For example, if the region is US, use the 35.222.81.194 IP address. |

> **Note:** `<agentix-tenant>` refers to the chosen subdomain of your Cortex AgentiX tenant, and `<region>` is the region in which your tenant is deployed.
>
> **Note:** The port is 443.

Egress is used for communication between Cortex AgentiX and customer resources.

- AU (Australia): 35.244.73.76
- AU (Australia): 35.201.22.63
- CA (Canada): 35.203.57.162
- CA (Canada): 35.203.90.79
- DE (Germany): 34.107.83.197
- DE (Germany): 34.159.53.97
- EU (Europe - Netherlands): 34.147.67.188
- EU (Europe - Netherlands): 34.90.16.31
- FA (France): 34.155.197.131
- FA (France): 34.155.5.100
- IN (India): 34.93.118.113
- IN (India): 35.244.5.205
- JP (Japan): 34.146.60.215
- JP (Japan): 34.84.93.160
- KR (South Korea): 34.64.189.205
- KR (South Korea): 34.64.45.118
- SG (Singapore): 35.240.144.192
- SG (Singapore): 35.240.255.15
- UK (United Kingdom): 34.142.3.42
- UK (United Kingdom): 34.142.44.136
- US (United States): 35.225.156.101
- US (United States): 34.69.88.119

### **In-app Help Center and notifications**

| FQDN | IP Addresses and Port |
| --- | --- |
| data.pendo.io | Port: 443 |
| pendo-static-5664029141630976.storage.googleapis.com | Port: 443 |

### **Email notifications**

IP address for all regions: 159.183.150.248

**App login and authentication**

| FQDN | IP address and port |
| --- | --- |
| https://sso.paloaltonetworks.com | Port: 443 |

**Required Resources for Federal (United States - Government)**

- `app-proxy.federal.paloaltonetworks.com`: IP address: 35.186.217.42
- `app-proxy.federal.paloaltonetworks.com`: Port: 443
- `api-`_`<xsoar-tenant>`_`.crtx.federal.paloaltonetworks.com`Used for API requests and responses.: IP address: 130.211.195.231
- `api-`_`<xsoar-tenant>`_`.crtx.federal.paloaltonetworks.com`Used for API requests and responses.: Port: 443
- **Outbound IPs for XSOAR SaaS Engines**: ​
- ​: 34.123.127.174:443
- ​: 34.71.135.18:443
- ​: 34.123.153.175:443
- ​: 35.223.253.2:443
- **App Login and Authentication**: ​
- `sso-fed.paloaltonetworks.com`: Port: 443
