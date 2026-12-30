# Secure your API landscape

Path: Cortex XDR Documentation > Protect your endpoints > Web and API Security (WAAS) > Secure your API landscape
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/web-and-api-security-waas/secure-your-api-landscape
Products: cortex-xdr
Summary: Discover, assess, monitor, and protect API traffic, endpoints, and specifications in Cortex XDR.
Part: 3 of 8
**Provider**
- Description: API Gateway:
- AWS
- GCP
- Azure
- Kong
- F5 BIG-IP LTM
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Asset Category                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Either **API Endpoint** or **API Specification**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Cloud Region                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Region of the cloud provider.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Asset Groups                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Assigned asset groups to the API endpoint.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Applications                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Shows the business applications related to the API endpoint. Clicking the application opens the **business application** page.
&gt; **Note:**
&gt; To link APIs to business applications, the two prerequisites must be met:
&gt; - The VM must have XDR agent with WAAS enabled.
&gt; - Applications must be defined in **Application Security Posture Management** (ASPM).
                                                                    |
| Relations                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | The **Relations** graph shows the connections between the API endpoint, API gateway, and VMs. This mirrors what's shown in the **Graph Search**.
Click the API Gateway or API Endpoint to view more details about the asset.

 |
| Account ID                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Cloud account ID.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Cases/Issues/Findings                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | The link from the number opens the page where you can review the details. Refer to **Cases and issues** for detailed information.
You can view all API security issues and cases detected by Cortex XDR.
                                                                                                                                                                                                                                                                                                                                                                 |
| **Related Assets**
Shows the data from the source of the traffic.
- If the source of the traffic is from the gateway, the related asset data shows AWS API Gateway or Azure Gateway, the name of the gateway, and the stage.
- If the source of the traffic is from a specification from the gateway, the related asset data shows the API specification, the name of the specification, and the gateway provider.
- If the source of the traffic is from the XDR agent, the related asset data shows the agent ID.
 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | API specification                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Name of the API specification.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Provider                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Cloud provider of the API specification.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

An issue is generated when the following **Detection Method** is triggered:

| Deployment option | Detection Method and Type | Description |
| --- | --- | --- |
| Agentless for Posture | **Detection Method**: API Posture Scanner | If Cortex XDR detects security vulnerabilities or compliance issues in the posture of an API during scanning, an issue is generated. |
| Agentless | **Detection Method**: API Traffic Scanner | If Cortex XDR detects anomalies, suspicious activities, or potential security threats in the network traffic of the APIs, an issue is generated. |
| Agent-based | **Type**: Security |  |
**Detection Method**: XDR Agent
 | If Cortex XDR detects threats from cloud workloads, an issue is generated.                                                                       |

**Endpoint Data**

Shows the details of the API endpoint, and the components associated with authentication, such as token type, request/response body schema, and usage statistics.

**API Endpoint**
- Description: API endpoint path used by applications to communicate with the server, enabling you to access data and execute actions.

**Method**
- Description: HTTP Method.

**Server**
- Description: Hosting server of the API.

**Query Parameters**
- Description: Parameters included in the API endpoint URL. Only the keys are stored to avoid saving personal identifiable information (PII)? For example, ID.

**Response Content Type**
- Description: Specifies the response type format transmitted from the server to the client, such as JSON or XML.

**Inspected Transactions**
- Description: Number of requests scanned by Cortex XDR.

**First Observed/Last Observed**
- Description: Timestamp of the first and last time the API was accessed.

**Last Changed**
- Description: Timestamp of when the API was updated.

**Sensitive Data Pattern**
- Description: Identifies sensitive data exposure risks.

**Authentication**
- Description: Specified the authentication of the API endpoint. Refer to Authentication Types.

**Request/Response Body Schema**
- Description: Shows the structure and format of the data that's included in the request. It shows expected data types, format, and organization of the response payload, such as the fields, attributes, and valid values.
The schema is created based on the request/response.
Cortex utilizes the [DSPM](https://docs-cortex.paloaltonetworks.com/r/Cortex-CLOUD/Cortex-Cloud-Posture-Management-Documentation/Cortex-Cloud-Data-Security) engine to analyze API traffic and classify sensitive data into two categories: **Data Profiles** and **Data Patterns**.
- Data Profiles: Represent the regulatory standards and compliance mandates that the API data is subject to. Example: PCI, GDPR, PII, HIPAA
- Data Patterns: specific data types and formats found within the API requests and responses. Example: Credit Card Numbers, SSN, Email Addresses, API Keys
 |
| Usage Statistics             | Shows the metrics for **Requests size distribution**, **Response size distribution**, and **Status code distribution**. Using these statistics can help assess usage patterns, identify performance issues, and help optimize the API to enhance its security posture.
You can hover over the metric bar to view details.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

