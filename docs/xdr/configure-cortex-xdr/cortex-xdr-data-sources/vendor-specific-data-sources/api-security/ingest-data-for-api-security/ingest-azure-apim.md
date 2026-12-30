# Ingest Azure APIM

Path: Cortex XDR Documentation > Configure Cortex XDR > Cortex XDR Data Sources and Connectors > Vendor-specific data sources and connectors > API Security > Ingest data for API security > Ingest Azure APIM
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/api-security/ingest-data-for-api-security/ingest-azure-apim
Products: cortex-xdr
Summary: Ingest Azure API Management traffic for Cortex XDR API security analysis.
> **Note:** **License**
>
> **Note:** Requires the Data Collection add-on.

Integrate Azure APIM with Cortex XDR to start scanning its APIs for potential threats and vulnerabilities.

You need to set up a policy that enables you to customize the behavior of managed APIs. You can configure the sending of HTTP request/response data to Cortex XDR. The data is saved and analyzed by API security modules, which provide information on the security risks associated with the APIs.

> **Note:** Microsoft Azure APIM service must be running before starting to configure the integration.

## Settings in Cortex XDR

In Cortex XDR, set up the Azure API Management data source to integrate with the Azure API Gateway.

1. From **Settings** → **Data Sources & Integrations** , click **+ Add New**, search for Azure API Management, then hover over it and click **Add**.
2. In the APIM Collector wizard, enter a relevant name and then click Create and Proceed.
3. Copy the key and paste it somewhere so that you can access it for later. If you forget to record the key and close the window, you must generate a new key and repeat this process.
4. Click Close.

## Settings in Azure APIM policy

Configure an inbound and outbound policy to send HTTP traffic data of the APIs to Cortex XDR. You can configure a policy for individual operations (endpoints) or all operations of a single API.

Follow the steps to configure the policy.

1. Log in to [Microsoft Azure](https://portal.azure.com/).
2. Go to API Management services and select the relevant service.
3.  From the left-hand menu, select APIs → Named values.

    > **Note:**
> From the URL, save the UUID and the resource group - `/resource/subscriptions//resourceGroups/`.
> The UUID is the Azure account/subscription ID and the resource group, which is the group where the APIM Service is defined.

4.  Configure the settings in each section. Follow the listed order.

    > **Note:**
> Use search to navigate to each section.

    **Named values**: Add these values:

    * cloud-account-id
      * Type: Plain
      * Value: The UUID you saved from the previous step.
    * cloud-resource-group
      * Type: Plain
      * Value: The resource group you saved from the previous step.
    * cortex-api-key
      * Type: Secret
      * Value: The token that you saved from data sources in Cortex.
    * cortex-api-url
      * Type: Plain
      * Value: The API URL from data sources in Cortex.
    * cortex-http-body-size-limit-bytes
      * Type: Plain
      * Value: 131072

    > **Note:**
> 131072 bytes = 128 KB. This value determines the size (in bytes) of request and response bodies to send to Cortex. Any bytes beyond this limit are truncated.

    **APIs**: From the left-hand menu, go to APIs → APIs.

    1. You can create a policy on a specific API or choose to create a policy on all APIs.
    2.  From Inbound Processing, click [image: code_bracket.png].

        The Policies screen opens. There are three sections:

        * `<inbound>`
        * `<backend>`
        * `<outbound>`

        The `<inbound>` includes the request before it's sent to the `<outbound>`. The parameters are saved before they're sent.

        Add the following inside the `<inbound>`:

        ```

        
        
        
        
```

        > **Note:**
> If any other inbound policies should be added, they must be added after these elements.

        The `<outbound>` includes the request before it returns a response.

        Add the following inside the `<outbound>` element, at the end, after the other child elements:

        ```

        
            {{cortex-api-url}}
            POST
            
                application/json
            
            
                {{cortex-api-key}}
            
            @{
                        string requestBody = context.Variables.GetValueOrDefault("requestBody");
                        string responseBody = context.Response.Body.As(preserveContent: true);
                        int bodySizeLimit = {{cortex-http-body-size-limit-bytes}};
                        bool requestBodySizeExceedsLimit = requestBody.Length > bodySizeLimit;
                        bool responseBodySizeExceedsLimit = responseBody.Length > bodySizeLimit;

                        return JsonConvert.SerializeObject(new {
                            accountId               = "{{cloud-account-id}}",
                            serviceId               = context.Deployment.ServiceId,
                            requestId               = context.RequestId,
                            url                     = context.Request.OriginalUrl,
                            httpMethod              = context.Request.Method,
                            requestBody             = requestBodySizeExceedsLimit ? requestBody.Substring(0, bodySizeLimit) : requestBody,
                            requestBodyTruncated    = requestBodySizeExceedsLimit,
                            requestHeaders          = JsonConvert.DeserializeObject(context.Variables.GetValueOrDefault("requestHeaders")),
                            timestamp               = new DateTimeOffset(context.Timestamp).ToUnixTimeMilliseconds(),
                            requestIpAddress        = context.Request.IpAddress,
                            statusCode              = context.Response.StatusCode,
                            responseBody            = responseBodySizeExceedsLimit ? responseBody.Substring(0, bodySizeLimit) : responseBody,
                            responseBodyTruncated   = responseBodySizeExceedsLimit,
                            responseHeaders         = context.Response.Headers,
                            region                  = context.Deployment.Region,
                            subscription            = context.Subscription,
                        });
                    }
            
        
        
        
```

        > **Warning:**
> If you want to add additional data to the , add it at the start of the  code.

    3. Click Save. Your APIM traffic collection is now configured. Request and response data for the configured endpoints are sent to Cortex XDR for inspection by API security modules.
5. Go to Azure API Management data source to validate that data is ingested from Azure APIM.
6. Do the following to remove the integration of Azure APIM with Cortex XDR:
   * Remove the snippets you added to the policies.
   * Remove the named values from the API service.
   * Delete the HTTP log collector from Data Sources & Integrations in Cortex.
