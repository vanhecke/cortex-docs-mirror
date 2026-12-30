# Log HTTP data

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Threat management > Analytics > AI Detection & Response in Cortex XSIAM > Collect prompt logs > Enable prompt log collection in Azure > Log HTTP data
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/analytics/ai-detection-and-response-in-cortex-xsiam-beta/collect-prompt-logs/enable-prompt-log-collection-in-azure/log-http-data
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/analytics/ai-detection-and-response-in-cortex-xdr/collect-prompt-logs/enable-prompt-log-collection-in-azure/log-http-data
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Configure Cortex XSIAM to collect HTTP data for AI Detection & Response monitoring and investigation.

Configure logging request and response payloads in Azure API Management.

1. In your Azure API Management instance, navigate to **APIs** → **Select an API**.
2. In the **Settings** tab, under **Diagnostics Settings**, select **Azure Monitor** and select **Enable**.
3. In **Advanced Options** select the following: **Backend Request** and **Backend Response**.
4. For **Backend Request**, enter the following headers:
   * Authorization
   * Api-key
   * User-Agent
   * Referer
   * Host
5. In **Number of payload bytes to log**, enter: **`8192`**. Click **Save**.
6. For **Backend Response**, enter the following headers:
   * apim-request-id
   * x-ms-rai-invoked
7. In **Number of payload bytes to log**, enter: **`8192`**. Click **Save**.

[image: log-http-data.png]
