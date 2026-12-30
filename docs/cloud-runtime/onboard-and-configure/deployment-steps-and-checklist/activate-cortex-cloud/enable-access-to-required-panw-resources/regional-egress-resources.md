# Regional egress resources

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Activate Cortex Cloud > Enable access to required PANW resources > Regional egress resources
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/activate-cortex-cloud/enable-access-to-required-panw-resources/regional-egress-resources
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/activate-cortex-cloud/enable-access-to-required-panw-resources/regional-egress-resources
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Allow regional Cortex Cloud egress traffic for tenant communication, EDR, Live Terminal, APIs, and Broker VM.

These are the core resources specific to your selected deployment region (for example, US, EU, JP). They handle the primary communication between your agents and your specific tenant (API, Heartbeats, Live Terminal, and EDR data uploads).

The following table describes the service definition, FQDNs, and App-ID coverage for your deployment. Unless specified, all ports are 443 (TCP). Select your region and allow outbound traffic to the corresponding FQDNs and IPs.

**Service definitions and regions**

| Service definition | FQDN | App-ID |
| --- | --- | --- |
| Egress tenant |  |  |
Connects to the Cortex Cloud tenant.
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

## Americas
**United States (US)**
- EGRESS (TENANT): 35.244.250.18
- LIVE TERMINAL: 35.190.88.43
- EDR & HEARTBEAT: 34.98.77.231
- API ACCESS: 35.222.81.194
- INDICATOR & VERDICT REQUESTS: 35.224.140.142
- BROKER VM: 104.155.131.72

**Brazil (BR)**
- EGRESS (TENANT): 34.96.83.202
- LIVE TERMINAL: 34.151.236.197
- EDR & HEARTBEAT: 136.110.146.246
- API ACCESS: 34.39.136.78
- INDICATOR & VERDICT REQUESTS: 34.39.195.104
- BROKER VM: 35.198.38.182

**Canada (CA)**
- EGRESS (TENANT): 34.120.31.199
- LIVE TERMINAL: 35.203.99.74
- EDR & HEARTBEAT: 34.96.120.25
- API ACCESS: 35.203.82.121
- INDICATOR & VERDICT REQUESTS: 35.203.35.23
- BROKER VM: 34.95.8.232

## EMEA (Europe, Middle East, Africa)
**France (FA)**
- EGRESS (TENANT): 34.111.134.57
- LIVE TERMINAL: 34.163.57.57
- EDR & HEARTBEAT: 34.36.155.211
- API ACCESS: 34.155.222.152
- INDICATOR & VERDICT REQUEST: 34.155.110.169
- BROKER VM: 34.155.90.61

**Germany (DE)**
- EGRESS (TENANT): 34.98.68.183
- LIVE TERMINAL: 34.107.61.141
- EDR & HEARTBEAT: 34.107.161.143
- API ACCESS: 34.107.57.23
- INDICATOR & VERDICT REQUEST: 35.242.201.199
- BROKER VM: 35.198.112.13

**Israel (IL)**
- EGRESS (TENANT): 34.111.129.144
- LIVE TERMINAL: 34.165.43.106
- EDR & HEARTBEAT: 34.128.157.130
- API ACCESS: 34.165.156.139
- INDICATOR & VERDICT REQUEST: 34.165.2.110
- BROKER VM: 34.165.24.222

**Italy (IT)**
- EGRESS (TENANT): 34.8.224.70
- LIVE TERMINAL: 34.154.154.5
- EDR & HEARTBEAT: 34.8.234.58
- API ACCESS: 34.154.195.120
- INDICATOR & VERDICT REQUEST: 34.154.230.76
- BROKER VM: 34.154.168.139

**Netherlands/ Europe (EU)**
- EGRESS (TENANT): 35.227.237.180
- LIVE TERMINAL: 35.244.251.25
- EDR & HEARTBEAT: 34.102.140.103
- API ACCESS: 34.90.67.58
- INDICATOR & VERDICT REQUEST: 34.90.71.103
- BROKER VM: 34.91.128.226

**Poland (PL)**
- EGRESS (TENANT): 34.117.240.208
- LIVE TERMINAL: 34.118.62.80
- EDR & HEARTBEAT: 35.190.13.237
- API ACCESS: 34.116.216.55
- INDICATOR & VERDICT REQUEST: 34.116.213.71
- BROKER VM: 34.116.176.97

**Qatar (QT)**
- EGRESS (TENANT): 35.190.0.180
- LIVE TERMINAL: 34.18.34.73
- EDR & HEARTBEAT: 34.107.129.254
- API ACCESS: 34.18.46.240
- INDICATOR & VERDICT REQUEST: 34.18.53.229
- BROKER VM: 34.18.37.73

**Saudi Arabia (SA)**
- EGRESS (TENANT): Old IP address: 35.244.157.127New IP address:34.166.176.146
- LIVE TERMINAL: 
- EDR & HEARTBEAT: 
- API ACCESS: 
- INDICATOR & VERDICT REQUEST: 
- BROKER VM: 

**34.166.54.6**
- EGRESS (TENANT): Old IP address:34.107.213.85New IP address:34.166.166.182
- LIVE TERMINAL: 
- EDR & HEARTBEAT: 
- API ACCESS: 
- INDICATOR & VERDICT REQUEST: 
- BROKER VM: 

**34.166.58.79**
- EGRESS (TENANT): 34.166.53.160
- LIVE TERMINAL: 34.166.55.153
- EDR & HEARTBEAT: 
- API ACCESS: 
- INDICATOR & VERDICT REQUEST: 
- BROKER VM: 

**South Africa (ZA)**
- EGRESS (TENANT): 34.149.165.12
- LIVE TERMINAL: 34.35.56.170
- EDR & HEARTBEAT: 35.190.79.68
- API ACCESS: 34.35.64.191
- INDICATOR & VERDICT REQUEST: 34.35.13.198
- BROKER VM: 34.35.45.251

**Spain (ES)**
- EGRESS (TENANT): 34.111.188.248
- LIVE TERMINAL: 34.175.18.78
- EDR & HEARTBEAT: 34.120.102.147
- API ACCESS: 34.175.30.176
- INDICATOR & VERDICT REQUEST: 34.175.205.166
- BROKER VM: 34.175.182.55

**Switzerland (CH)**
- EGRESS (TENANT): 34.111.6.153
- LIVE TERMINAL: 34.65.213.226
- EDR & HEARTBEAT: 34.149.180.250
- API ACCESS: 34.65.248.119
- INDICATOR & VERDICT REQUEST: 34.65.137.215
- BROKER VM: 34.65.51.103

**United Kingdom (UK)**
- EGRESS (TENANT): 34.120.87.77
- LIVE TERMINAL: 35.242.159.176
- EDR & HEARTBEAT: 35.244.133.254
- API ACCESS: 34.89.56.78
- INDICATOR & VERDICT REQUEST: 34.89.42.214
- BROKER VM: 35.197.219.110

## JPAC (Asia-Pacific)
**Australia (AU)**
- EGRESS (TENANT): 34.120.229.65
- LIVE TERMINAL: 35.244.66.177
- EDR & HEARTBEAT: 34.102.237.151
- API ACCESS: 35.189.18.208
- INDICATOR & VERDICT REQUESTS: 35.201.23.188
- BROKER VM: 35.244.93.0

**Delhi (DL)**
- EGRESS (TENANT): 34.8.67.192
- LIVE TERMINAL: 34.131.116.135
- EDR & HEARTBEAT: 136.110.132.208
- API ACCESS: 34.131.165.103
- INDICATOR & VERDICT REQUESTS: 34.131.47.126
- BROKER VM: 34.131.131.141

**India (IN)**
- EGRESS (TENANT): 35.186.207.80
- LIVE TERMINAL: 35.200.146.253
- EDR & HEARTBEAT: 34.120.213.187
- API ACCESS: 35.200.158.164
- INDICATOR & VERDICT REQUESTS: 35.244.57.196
- BROKER VM: 35.200.234.99

**Indonesia (ID)**
- EGRESS (TENANT): 34.111.58.152
- LIVE TERMINAL: 34.101.214.157
- EDR & HEARTBEAT: 34.128.156.84
- API ACCESS: 34.128.115.238
- INDICATOR & VERDICT REQUESTS: 34.101.155.198
- BROKER VM: 34.101.101.170

**Japan (JP)**
- EGRESS (TENANT): 35.241.28.254
- LIVE TERMINAL: 34.84.201.32
- EDR & HEARTBEAT: 34.95.66.187
- API ACCESS: 34.84.125.129
- INDICATOR & VERDICT REQUESTS: 34.84.225.105
- BROKER VM: 34.85.74.43

**Singapore (SG)**
- EGRESS (TENANT): 34.117.211.129
- LIVE TERMINAL: 34.87.61.186
- EDR & HEARTBEAT: 34.120.142.18
- API ACCESS: 34.87.83.144
- INDICATOR & VERDICT REQUESTS: 35.247.161.94
- BROKER VM: 34.87.167.125

**South Korea (KR)**
- EGRESS (TENANT): 34.54.5.247
- LIVE TERMINAL: 34.22.66.91
- EDR & HEARTBEAT: 34.54.155.245
- API ACCESS: 34.64.54.175
- INDICATOR & VERDICT REQUESTS: 34.64.228.117
- BROKER VM: 34.64.46.249

**Taiwan (TW)**
- EGRESS (TENANT): 34.160.28.41
- LIVE TERMINAL: 34.80.34.30
- EDR & HEARTBEAT: 34.149.248.76
- API ACCESS: 35.234.8.249
- INDICATOR & VERDICT REQUESTS: 35.229.186.216
- BROKER VM: 34.80.230.166
