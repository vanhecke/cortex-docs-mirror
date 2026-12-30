# Regional egress resources

Path: Cortex Data Security Documentation > Onboard and configure > Deployment checklist > Activation > Enable access to required PANW resources > Regional egress resources
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/deployment-checklist/activation/enable-access-to-required-panw-resources/regional-egress-resources
Products: cortex-data-security
These are the core resources specific to your selected deployment region (for example, US, EU, JP). They handle the primary communication between your agents and your specific tenant (API, Heartbeats, Live Terminal, and EDR data uploads).

The following table describes the service definition, FQDNs, and App-ID coverage for your deployment. Unless specified, all ports are 443 (TCP). Select your region and allow outbound traffic to the corresponding FQDNs and IPs.

## Service definitions and regions

| Service definition | FQDN | App-ID |
| --- | --- | --- |
| Egress tenant |  |  |
Connects to the Cortex Data Security tenant.
                                                                                                                                              | `<tenant-name>.xdr.<region>.paloaltonetworks.com`                                                                                  | `cortex-xdr`               |
| Live Terminal
Used in live terminal flow for real-time shell sessions
                                                                                                                                   | `https://lrc-.paloaltonetworks.com`
`wss://lrc-.paloaltonetworks.com`
 | `cortex-xdr`               |
| Endpoint Detection and Response (EDR)
Used for EDR data upload. Includes telemetry logs, process executions, and security events that the Cortex XDR agent captures and sends to the cloud for analysis
 | `dc-<tenant-name>.traps.paloaltonetworks.com`                                                                                      | `traps-management-service` |
| Heartbeat
Used for all other requests between the XDR agent and the tenant, including heartbeat, uploads, action results, and scan reports.
                                                             | `ch-<tenant-name>.traps.paloaltonetworks.com`                                                                                      | `traps-management-service` |
| API Access
Used for API requests and responses and to connect to an engine.
                                                                                                                             | `api-<tenant-name>.xdr.<region>.paloaltonetworks.com`                                                                              | N/a                        |
| Indicator
Used to download the IOC indicators from the tenant. Downloading lists of bad IPs, domains, or hashes to block locally.
                                                                       | `xdr-<region>-<project ID>-tim-indicators.storage.googleapis.com`                                                                  | `traps-management-service` |
| Verdict requests
Used for get-verdict requests. For example, checking if a specific file hash is known to be malware.
                                                                                   | `cc-<tenant-name>.traps.paloaltonetworks.com`                                                                                      | `traps-management-service` |
| Broker VM
Connection for the Broker VM
                                                                                                                                                                  | `br-<tenant-name>`_`.xdr.`_`<region>.paloaltonetworks.com`                                                                         | N/a                        |

The following table lists the required resources by region. Unless specified, all ports are 443 (TCP).

### Americas
**United States (US)**
- Egress (tenant): 35.244.250.18
- Live Terminal: 35.190.88.43
- EDR & Heartbeat: 34.98.77.231
- API Access: 35.222.81.194
- Indicator & Verdict requests: 35.224.140.142
- Broker VM: 104.155.131.72

**Brazil (BR)**
- Egress (tenant): 34.96.83.202
- Live Terminal: 34.151.236.197
- EDR & Heartbeat: 136.110.146.246
- API Access: 34.39.136.78
- Indicator & Verdict requests: 34.39.195.104
- Broker VM: 35.198.38.182

**Canada (CA)**
- Egress (tenant): 34.120.31.199
- Live Terminal: 35.203.99.74
- EDR & Heartbeat: 34.96.120.25
- API Access: 35.203.82.121
- Indicator & Verdict requests: 35.203.35.23
- Broker VM: 34.95.8.232

### EMEA (Europe, Middle East, Africa)
**France (FA)**
- Egress (tenant): 34.111.134.57
- Live Terminal: 34.163.57.57
- EDR & Heartbeat: 34.36.155.211
- API Access: 34.155.222.152
- Indicator & Verdict request: 34.155.110.169
- Broker VM: 34.155.90.61

**Germany (DE)**
- Egress (tenant): 34.98.68.183
- Live Terminal: 34.107.61.141
- EDR & Heartbeat: 34.107.161.143
- API Access: 34.107.57.23
- Indicator & Verdict request: 35.242.201.199
- Broker VM: 35.198.112.13

**Israel (IL)**
- Egress (tenant): 34.111.129.144
- Live Terminal: 34.165.43.106
- EDR & Heartbeat: 34.128.157.130
- API Access: 34.165.156.139
- Indicator & Verdict request: 34.165.2.110
- Broker VM: 34.165.24.222

**Italy (IT)**
- Egress (tenant): 34.8.224.70
- Live Terminal: 34.154.154.5
- EDR & Heartbeat: 34.8.234.58
- API Access: 34.154.195.120
- Indicator & Verdict request: 34.154.230.76
- Broker VM: 34.154.168.139

**Netherlands/Europe (EU)**
- Egress (tenant): 
- Live Terminal: 
- EDR & Heartbeat: 
- API Access: 
- Indicator & Verdict request: 
- Broker VM: 

**35.227.237.180**
- Egress (tenant): 35.244.251.25
- Live Terminal: 34.102.140.103
- EDR & Heartbeat: 34.90.67.58
- API Access: 34.90.71.103
- Indicator & Verdict request: 34.91.128.226
- Broker VM: 

**Poland (PL)**
- Egress (tenant): 34.117.240.208
- Live Terminal: 34.118.62.80
- EDR & Heartbeat: 35.190.13.237
- API Access: 34.116.216.55
- Indicator & Verdict request: 34.116.213.71
- Broker VM: 34.116.176.97

**Qatar (QT)**
- Egress (tenant): 35.190.0.180
- Live Terminal: 34.18.34.73
- EDR & Heartbeat: 34.107.129.254
- API Access: 34.18.46.240
- Indicator & Verdict request: 34.18.53.229
- Broker VM: 34.18.37.73

**Saudi Arabia (SA)**
- Egress (tenant): 35.244.157.127
- Live Terminal: 34.166.54.6
- EDR & Heartbeat: 34.107.213.85
- API Access: 34.166.58.79
- Indicator & Verdict request: 34.166.53.160
- Broker VM: 34.166.55.153

**South Africa (ZA)**
- Egress (tenant): 34.149.165.12
- Live Terminal: 34.35.56.170
- EDR & Heartbeat: 35.190.79.68
- API Access: 34.35.64.191
- Indicator & Verdict request: 34.35.13.198
- Broker VM: 34.35.45.251

**Spain (ES)**
- Egress (tenant): 34.111.188.248
- Live Terminal: 34.175.18.78
- EDR & Heartbeat: 34.120.102.147
- API Access: 34.175.30.176
- Indicator & Verdict request: 34.175.205.166
- Broker VM: 34.175.182.55

**Switzerland (CH)**
- Egress (tenant): 34.111.6.153
- Live Terminal: 34.65.213.226
- EDR & Heartbeat: 34.149.180.250
- API Access: 34.65.248.119
- Indicator & Verdict request: 34.65.137.215
- Broker VM: 34.65.51.103

**United Kingdom (UK)**
- Egress (tenant): 34.120.87.77
- Live Terminal: 35.242.159.176
- EDR & Heartbeat: 35.244.133.254
- API Access: 34.89.56.78
- Indicator & Verdict request: 34.89.42.214
- Broker VM: 35.197.219.110

### JPAC (Asia-Pacific)
**Australia (AU)**
- Egress (tenant): 34.120.229.65
- Live Terminal: 35.244.66.177
- EDR & Heartbeat: 34.102.237.151
- API Access: 35.189.18.208
- Indicator & Verdict requests: 35.201.23.188
- Broker VM: 35.244.93.0

**Delhi (DL)**
- Egress (tenant): 34.8.67.192
- Live Terminal: 34.131.116.135
- EDR & Heartbeat: 136.110.132.208
- API Access: 34.131.165.103
- Indicator & Verdict requests: 34.131.47.126
- Broker VM: 34.131.131.141

**India (IN)**
- Egress (tenant): 35.186.207.80
- Live Terminal: 35.200.146.253
- EDR & Heartbeat: 34.120.213.187
- API Access: 35.200.158.164
- Indicator & Verdict requests: 35.244.57.196
- Broker VM: 35.200.234.99

**Indonesia (ID)**
- Egress (tenant): 34.111.58.152
- Live Terminal: 34.101.214.157
- EDR & Heartbeat: 34.128.156.84
- API Access: 34.128.115.238
- Indicator & Verdict requests: 34.101.155.198
- Broker VM: 34.101.101.170

**Japan (JP)**
- Egress (tenant): 35.241.28.254
- Live Terminal: 34.84.201.32
- EDR & Heartbeat: 34.95.66.187
- API Access: 34.84.125.129
- Indicator & Verdict requests: 34.84.225.105
- Broker VM: 34.85.74.43

**Singapore (SG)**
- Egress (tenant): 34.117.211.129
- Live Terminal: 34.87.61.186
- EDR & Heartbeat: 34.120.142.18
- API Access: 34.87.83.144
- Indicator & Verdict requests: 35.247.161.94
- Broker VM: 34.87.167.125

**South Korea (KR)**
- Egress (tenant): 34.54.5.247
- Live Terminal: 34.22.66.91
- EDR & Heartbeat: 34.54.155.245
- API Access: 34.64.54.175
- Indicator & Verdict requests: 34.64.228.117
- Broker VM: 34.64.46.249

**Taiwan (TW)**
- Egress (tenant): 34.160.28.41
- Live Terminal: 34.80.34.30
- EDR & Heartbeat: 34.149.248.76
- API Access: 35.234.8.249
- Indicator & Verdict requests: 35.229.186.216
- Broker VM: 34.80.230.166
