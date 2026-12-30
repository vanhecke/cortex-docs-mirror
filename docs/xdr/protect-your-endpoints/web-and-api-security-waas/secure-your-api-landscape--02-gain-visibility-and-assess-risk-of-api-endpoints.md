# Secure your API landscape

Path: Cortex XDR Documentation > Protect your endpoints > Web and API Security (WAAS) > Secure your API landscape
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/web-and-api-security-waas/secure-your-api-landscape
Products: cortex-xdr
Summary: Discover, assess, monitor, and protect API traffic, endpoints, and specifications in Cortex XDR.
Part: 2 of 8
### Gain visibility and assess risk of API endpoints

Cortex XDR API endpoints provide an overview of the API assets across cloud providers and data sources (for example: API Gateway, API specification), enabling you to analyze, assess, and implement security measures to safeguard against security risks and potential vulnerabilities.

In addition to observing API traffic, Cortex XDR scans AWS and Azure API gateway, and extracts the API specification files. Once the specification files are in the inventory, Cortex XDR scans them for misconfigurations and vulnerabilities, providing insights into your API landscape.

At a glance, we see a graphical representation of the APIs per cloud provider, including On-prem, and APIs per discovery source, including XDR agent.

[image: api_security_endpoints_graph.png]

You can filter in by provider or by discovery source.

The following table lists the fields that are available for each API endpoint.

- Server: Hosting server of the API.
- Path: API endpoint path is used by applications to communicate with the server, enabling you to access data and execute actions.
- API Category: Associated category of the API. For example, the API could be associated with **Payment**.
- HTTP method: Get
- HTTP method: Post
- HTTP method: Put
- HTTP method: Patch
- HTTP method: Delete
- HTTP method: Head
- HTTP method: Options
- HTTP method: Trace
- HTTP method: Connect
- Risk factors: Internet Exposure ([image: internet_exposure_icon.png])
- Risk factors: Sensitive Data ([image: sensitive_data.png])
- Risk factors: No Authentication ([image: no_authentication.png])
- Risk factors: No Encryption ([image: no_encryption.png])
- Risk factors: Insecure Encryption
- Risk factors: Unknown Encryption
- API spec name: API specification name is obtained from the `title` field of the specification imported to Cortex XDR.
- API spec conformance: **Undefined**: Indicates that the endpoint from the gateway is not found in any known specification document.
- API spec conformance: **Match**: Indicates there's a match between the API path of the endpoint and a specification.
- API spec conformance: **Mismatch**: Indicates that the API path is the same in the endpoint and specification, but there is a missing query parameter in the specification.
- API spec conformance: **Conflict**: Indicates when the API endpoint matches more than one API specification file.
- Provider: GCP
- Provider: AWS
- Provider: Azure
- Provider: On-Prem
- Source: Kong
- Source: Configuration [image: source_configuration.png]: Indicates that the source is from the API specification.
- Source: Azure API Management
- Source: Apigee
- Source: Amazon API Gateway
- Source: XDR Agent
- Source: F5 BIG-IP LTM
- Inspected: Number of requests or connections that have been analyzed and verified by Cortex XDR.
- Request/Response Sensitive Data: Shows the sensitive data type in the request/response, such as passwords, credit card numbers, SSNs, or bank account numbers. Refer to **What is Cortex Cloud Data Classification?** for more information.
> **Note:**
> Data classification findings are only available for enabled profiles.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Request/Response Content Types  | Data format sent/received in the request/response of the API calls.
- application/json
- application/xml
- application/x-www-form-urlencoded
- multipart/form-data
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Request/Response Data Patterns  | Data pattern types such as Credit Card Numbers, SSN, Email Addresses, API Keys.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Request/Response Data Profiles  | Data profile types such as PCI, GDPR, PII, HIPAA.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Schema                          | Protocol used to access the API resource:
- HTTP
- HTTPS
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Authentication Types            | Authentication methods include the following options:
- API key
- Basic
- OAuth
- OIDC
- Learning &gt; **Note:** &gt; Indicates that a JSON Web Token was identified, but it is unknown how to determine its type from the given string. It could be a non-standard JSON Web Token creation algorithm.
- Unknown: Indicates that the authentication method couldn't be identified.
- Authentication not detected: Indicates that the API does not require authentication.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Discovery Method                | Based on asset discovery:
- HTTP
- Logs
- Traffic mirroring
- Configuration
- Unknown
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Asset Status                    | The API's status is **Active** only when both an API gateway and an API specification are present; otherwise, it's deleted. An **Inactive** status means the endpoint is defined in the specification but isn't receiving traffic via the gateway.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Cloud                           | Cloud provider where the agent is running. In case of on-prem, this field shows **On-prem**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Provider Type                   | Indicates the cloud service provider:
- CSP
- On Prem
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Region                          | Region of the hosting server.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

When clicking on a specific API endpoint, a side card opens. Each tab includes detailed information as described.

**Overview**

Shows the highlights and properties of the API endpoint.

**Highlights**
- Description: Provides an overview of the status of the asset, such as severity type, internet exposure status, and if it includes sensitive data.

**Asset ID**
- Description: UAI (Unified Asset Inventory) ID

