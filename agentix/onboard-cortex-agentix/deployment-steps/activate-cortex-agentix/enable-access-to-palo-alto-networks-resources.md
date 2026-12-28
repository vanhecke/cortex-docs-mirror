---
description: >-
  Depending on your network environment settings, you may need to enable network
  access to the Cortex AgentiX resources.
tags:
  - cortex-agentix
---

# Enable access to Palo Alto Networks resources

After you receive your account details, in your firewall configuration, enable and verify access to Cortex AgentiX communication servers, storage buckets, and various resources.

{% hint style="info" %}
Some of the IP addresses required for access are registered in the United States. As a result, some GeoIP databases do not correctly pinpoint the location from which IP addresses are used.
{% endhint %}

Data Residency & Transmission:

* Data at Rest: All customer data at rest is stored strictly within your selected deployment region.
* Standard Deployments: By default, connection endpoints utilize global edge acceleration (Global Load Balancing) to optimize connection performance and volumetric DDoS resilience, with traffic fully encrypted in transit to the deployment region.
* Regional Only Compliance Deployments: For organizations with strict local regulatory requirements mandating that network traffic and TLS termination remain strictly within national borders, dedicated Regional Load Balancer endpoints are available upon request. When configured with regional endpoints, all data transmission and TLS handshakes terminate strictly within the specified cloud region.

For IP address ranges in Google Cloud Platform (GCP), view the following tables for IP address coverage for your deployment:

* [https://www.gstatic.com/ipranges/goog.json](https://www.gstatic.com/ipranges/goog.json): IP address subnet ranges
* [https://www.gstatic.com/ipranges/cloud.json](https://www.gstatic.com/ipranges/cloud.json): IP address ranges associated with your region

In your firewall configuration, enable the following resources:

| FQDN                                                       | Description                                                                                                                                                                                                               |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `\<agentix-tenant>.xdr.\<region>.paloaltonetworks.com`     | Used to connect to Palo Alto Networks. For the relevant region and IP address, see the **IP Address to connect to Cortex AgentiX** column below. For example, if the region is US, use the 35.244.250.18 IP address.      |
| `api-\<agentix-tenant>.xdr.\<region>.paloaltonetworks.com` | Used for API requests and responses and to connect to an engine. For the relevant region and IP address, see the **API/EDL IP Address** column below. For example, if the region is US, use the 35.222.81.194 IP address. |
| `ext-\<agentix-tenant>.xdr.\<region>.paloaltonetworks.com` | Used for EDL (long-running integrations). For the relevant region and IP address, see the **API/EDL IP Address** column below. For example, if the region is US, use the 35.222.81.194 IP address.                        |

{% hint style="info" %}
`<agentix-tenant>` refers to the chosen subdomain of your Cortex AgentiX tenant, and `<region>` is the region in which your tenant is deployed.

The port is 443.
{% endhint %}

Egress is used for communication between Cortex AgentiX and customer resources.

| Region                    | IP Address to connect to Cortex AgentiX | API/EDL IP Address | Outbound IPs for engines                               |
| ------------------------- | --------------------------------------- | ------------------ | ------------------------------------------------------ |
| AU (Australia)            | 34.120.229.65                           | 35.189.18.208      | <ul><li>35.244.73.76</li><li>35.201.22.63</li></ul>    |
| CA (Canada)               | 34.120.31.199                           | 35.203.82.121      | <ul><li>35.203.57.162</li><li>35.203.90.79</li></ul>   |
| DE (Germany)              | 34.98.68.183                            | 34.107.57.23       | <ul><li>34.107.83.197</li><li>34.159.53.97</li></ul>   |
| EU (Europe - Netherlands) | 35.227.237.180                          | 34.90.67.58        | <ul><li>34.147.67.188</li><li>34.90.16.31</li></ul>    |
| FA (France)               | 34.111.134.57                           | 34.155.222.152     | <ul><li>34.155.197.131</li><li>34.155.5.100</li></ul>  |
| IN (India)                | 35.186.207.80                           | 35.200.158.164     | <ul><li>34.93.118.113</li><li>35.244.5.205</li></ul>   |
| JP (Japan)                | 35.241.28.254                           | 34.84.125.129      | <ul><li>34.146.60.215</li><li>34.84.93.160</li></ul>   |
| KR (South Korea)          | 34.54.5.247                             | 34.64.54.175       | <ul><li>34.64.189.205</li><li>34.64.45.118</li></ul>   |
| SG (Singapore)            | 34.117.211.129                          | 34.87.83.144       | <ul><li>35.240.144.192</li><li>35.240.255.15</li></ul> |
| UK (United Kingdom)       | 34.120.87.77                            | 34.89.56.78        | <ul><li>34.142.3.42</li><li>34.142.44.136</li></ul>    |
| US (United States)        | 35.244.250.18                           | 35.222.81.194      | <ul><li>35.225.156.101</li><li>34.69.88.119</li></ul>  |

### **In-app Help Center and notifications**

| FQDN                                                 | IP Addresses and Port |
| ---------------------------------------------------- | --------------------- |
| data.pendo.io                                        | Port: 443             |
| pendo-static-5664029141630976.storage.googleapis.com | Port: 443             |

### **Email notifications**

IP address for all regions: 159.183.150.248

**App login and authentication**

| FQDN                             | IP address and port |
| -------------------------------- | ------------------- |
| https://sso.paloaltonetworks.com | Port: 443           |

**Required Resources for Federal (United States - Government)**

| FQDN                                                                                             | IP Addresses and Port                                                                                                                                                |
| ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `app-proxy.federal.paloaltonetworks.com`                                                         | <ul><li>IP address: 35.186.217.42</li><li>Port: 443</li></ul>                                                                                                        |
| `api-`_`<xsoar-tenant>`_`.crtx.federal.paloaltonetworks.com`Used for API requests and responses. | <ul><li>IP address: 130.211.195.231</li><li>Port: 443</li></ul>                                                                                                      |
| **Outbound IPs for XSOAR SaaS Engines**                                                          | ​                                                                                                                                                                    |
| ​                                                                                                | <p>FedRAMP Moderate</p><ul><li>34.123.127.174:443</li><li>34.71.135.18:443</li></ul><p>FedRAMP High</p><ul><li>34.123.153.175:443</li><li>35.223.253.2:443</li></ul> |
| **App Login and Authentication**                                                                 | ​                                                                                                                                                                    |
| `sso-fed.paloaltonetworks.com`                                                                   | Port: 443                                                                                                                                                            |
