# Resources required to enable access to XDR collectors

Path: Cortex Cloud Runtime Security > Cortex Cloud Data Sources and Connectors > Generic on-premise data collectors > XDR Collectors > Resources required to enable access to XDR collectors
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/xdr-collectors/resources-required-to-enable-access-to-xdr-collectors
Products: cortex-cloud, cortex-cloud-runtime
To enable access to XDR Collectors components, you must allow access to various Palo Alto Networks resources. If you use the specific Palo Alto Networks [App-IDs](https://docs.paloaltonetworks.com/pan-os/8-1/pan-os-admin/app-id) indicated in the table, you do not need to explicitly allow access to the resource. A dash (-) indicates there is no App-ID coverage for a resource.

> **Note:** Some of the IP addresses required for access are registered in the United States. As a result, some GeoIP databases do not correctly pinpoint the location in which IP addresses are used. All customer data is stored in your deployment region, regardless of the IP address registration and restricts data transmission through any infrastructure to that region. For considerations, see [Plan and prepare](file:///document/preview/914342#UUID-5822a3de-172f-230e-83e3-642121116a63)Plan and prepare.
>
> **Note:** Throughout this topic, `<xsiam-tenant>` refers to the chosen subdomain of your Cortex Cloud tenant and `<region>` is the region in which your Strata Logging Service is deployed.

Refer to the following tables for the FQDNs, IP addresses, ports, and App-ID coverage for your deployment.

For IP address ranges in GCP, refer to the following tables for IP address coverage for your deployment.

* [https://www.gstatic.com/ipranges/goog.json](https://www.gstatic.com/ipranges/goog.json): Refer to this list to look up and allow access to the IP address ranges subnets.
* [https://www.gstatic.com/ipranges/cloud.json](https://www.gstatic.com/ipranges/cloud.json): Refer to this list to look up and allow access to the IP address ranges associated with your region.

The following table shows the required resources by region.

- Used to connect to the Cortex Cloud management console.: US (United States): 35.244.250.18
- Used to connect to the Cortex Cloud management console.: EU (Europe): 35.227.237.180
- Used to connect to the Cortex Cloud management console.: CA (Canada): 34.120.31.199
- Used to connect to the Cortex Cloud management console.: UK (United Kingdom): 34.120.87.77
- Used to connect to the Cortex Cloud management console.: JP (Japan): 35.241.28.254
- Used to connect to the Cortex Cloud management console.: SG (Singapore): 34.117.211.129
- Used to connect to the Cortex Cloud management console.: AU (Australia): 34.120.229.65
- Used to connect to the Cortex Cloud management console.: DE (Germany): 34.98.68.183
- Used to connect to the Cortex Cloud management console.: IN (India): 35.186.207.80
- Used to connect to the Cortex Cloud management console.: CH (Switzerland): 34.111.6.153
- Used to connect to the Cortex Cloud management console.: PL (Poland): 34.117.240.208
- Used to connect to the Cortex Cloud management console.: TW (Taiwan): 34.160.28.41
- Used to connect to the Cortex Cloud management console.: QT (Qatar): 35.190.0.180
- Used to connect to the Cortex Cloud management console.: FA (France): 34.111.134.57
- Used to connect to the Cortex Cloud management console.: IL (Israel): 34.111.129.144
- Used to connect to the Cortex Cloud management console.: SA (Saudi Arabia): 35.244.157.127
- Used to connect to the Cortex Cloud management console.: ID (Indonesia): 34.111.58.152
- Used to connect to the Cortex Cloud management console.: ES (Spain): 34.111.188.248
- Used to connect to the Cortex Cloud management console.: IT (Italy): 34.8.224.70
- Used to connect to the Cortex Cloud management console.: KR (South Korea): 34.54.5.247
- Used to connect to the Cortex Cloud management console.: ZA (South Africa): 34.149.165.12
- `distributions.traps.paloaltonetworks.com` Used for the first request in registration flow where the agent passes the distribution id and obtains the `ch-.traps.paloaltonetworks.com` of its tenant.: IP address: 35.223.6.69
- `distributions.traps.paloaltonetworks.com` Used for the first request in registration flow where the agent passes the distribution id and obtains the `ch-.traps.paloaltonetworks.com` of its tenant.: Port: 443
- `panw-xdr-installers-prod-us.storage.googleapis.com` Used to download installers for upgrade actions from the server.This storage bucket is used for all regions.: IP ranges in GCP
- `panw-xdr-installers-prod-us.storage.googleapis.com` Used to download installers for upgrade actions from the server.This storage bucket is used for all regions.: Port: 443
- `global-content-profiles-policy.storage.googleapis.com` Used to download content updates.: IP ranges in GCP
- `global-content-profiles-policy.storage.googleapis.com` Used to download content updates.: Port: 443
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: US (United States): 34.98.77.231
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: EU (Europe): 34.102.140.103
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: CA (Canada): 34.96.120.25
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: UK (United Kingdom): 35.244.133.254
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: JP (Japan): 34.95.66.187
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: SG (Singapore): 34.120.142.18
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: AU (Australia): 34.102.237.151
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: DE (Germany): 34.107.161.143
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: IN (India): 34.120.213.188
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: CH (Switzerland): 34.149.180.250
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: PL (Poland): 35.190.13.237
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: TW (Taiwan): 34.149.248.76
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: QT (Qatar): 34.107.129.254
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: FA (France): 34.36.155.211
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: IL (Israel): 34.128.157.130
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: SA (Saudi Arabia): 34.107.213.85
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: ID (Indonesia): 34.128.156.84
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: ES (Spain): 34.120.102.147
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: IT (Italy): 34.8.234.58
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: KR (South Korea): 34.54.155.245
- `ch-.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: ZA (South Africa): 35.190.79.68
- Used for API requests and responses.: US (United States): 35.222.81.194
- Used for API requests and responses.: EU (Europe): 34.90.67.58
- Used for API requests and responses.: CA (Canada): 35.203.82.121
- Used for API requests and responses.: UK (United Kingdom): 34.89.56.78
- Used for API requests and responses.: JP (Japan): 34.84.125.129
- Used for API requests and responses.: SG (Singapore): 34.87.83.144
- Used for API requests and responses.: AU (Australia): 35.189.18.208
- Used for API requests and responses.: DE (Germany): 34.107.57.23
- Used for API requests and responses.: IN (India): 35.200.158.164
- Used for API requests and responses.: CH (Switzerland): 34.65.248.119
- Used for API requests and responses.: PL (Poland): 34.116.216.55
- Used for API requests and responses.: TW (Taiwan): 35.234.8.249
- Used for API requests and responses.: QT (Qatar): 34.18.46.240
- Used for API requests and responses.: FA (France): 34.155.222.152
- Used for API requests and responses.: IL (Israel): 34.165.156.139
- Used for API requests and responses.: SA (Saudi Arabia): 34.166.58.79
- Used for API requests and responses.: ID (Indonesia): 34.128.115.238
- Used for API requests and responses.: ES (Spain): 34.175.30.176
- Used for API requests and responses.: IT (Italy): 34.154.195.120
- Used for API requests and responses.: KR (South Korea): 34.64.54.175
- Used for API requests and responses.: ZA (South Africa): 34.35.64.191
- **Log forwarding to a syslog receiver**:  — 
- See [Integrate a syslog receiver](../../../onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/integrate-a-syslog-receiver.md) for information about log forwarding IP addresses per region for syslog receivers.:  — 

The following table lists the required resources for Federal (United States - Government).

- `distributions-prod-fed.traps.paloaltonetworks.com` Used for the first request in registration flow where the agent passes the distribution ID and obtains the `ch-<xsiam-tenant>.traps.paloaltonetworks.com` of its tenant.: IP address: 104.198.132.24
- `distributions-prod-fed.traps.paloaltonetworks.com` Used for the first request in registration flow where the agent passes the distribution ID and obtains the `ch-<xsiam-tenant>.traps.paloaltonetworks.com` of its tenant.: Port: 443
- `panw-xdr-installers-prod-fr.storage.googleapis.com` Used to download installers for upgrade actions from the server.: IP ranges in GCP
- `panw-xdr-installers-prod-fr.storage.googleapis.com` Used to download installers for upgrade actions from the server.: Port: 443
- `global-content-profiles-policy-prod-fr.storage.googleapis.com` Used to download content updates.: IP ranges in GCP
- `global-content-profiles-policy-prod-fr.storage.googleapis.com` Used to download content updates.: Port: 443
- `ch-<xdr-tenant>.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: IP address: 130.211.195.231
- `ch-<xdr-tenant>.traps.paloaltonetworks.com` Used for all other requests between the agent and its tenant server including heartbeat, uploads, action results, and scan reports.: Port: 443
- `api-<xdr-tenant>.xdr.federal.paloaltonetworks.com` Used for API requests and responses.: IP address: 130.211.195.231
- `api-<xdr-tenant>.xdr.federal.paloaltonetworks.com` Used for API requests and responses.: Port: 443
- **Log forwarding to a syslog receiver**:  —  — 
- See [Integrate a syslog receiver](../../../onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/integrate-a-syslog-receiver.md) for information about log forwarding IP addresses per region for syslog receivers.:  —  — 
