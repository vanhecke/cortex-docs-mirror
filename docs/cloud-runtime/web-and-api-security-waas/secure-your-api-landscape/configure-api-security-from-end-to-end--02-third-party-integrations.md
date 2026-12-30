# Configure API security from end to end

Path: Cortex Cloud Runtime Security > Web and API Security (WAAS) > Secure your API landscape > Configure API security from end to end
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/web-and-api-security-waas/secure-your-api-landscape/configure-api-security-from-end-to-end
Products: cortex-cloud-runtime, cortex-cloud
Summary: Secure your API landscape through third-party integrations and agent-based protection policies.
Part: 2 of 5
### Third-party integrations

Easily configure the settings in both Cortex Cloud and your cloud service to retrieve and collect API data for further analysis by Cortex's comprehensive [API security](gain-visibility-and-assess-risk-of-api-endpoints.md) capabilities, which provide a transparent view of API traffic, helping to identify potential security threats.

**Ingest AWS API Gateway**

Integrate AWS API Gateway with Cortex Cloud to begin scanning the APIs for potential threats and vulnerabilities.

**Settings in Cortex Cloud**

In Cortex Cloud, set up the **AWS API Gateway** data source to integrate with the AWS API Gateway.

1. From **Settings** → **Data Sources** , click [image: add_data_source.png] and search for **AWS API Gateway** and then click **Connect** or **Connect Another Instance**.
2. In the **AWS API Collector** wizard, enter a relevant name and click **Create and Proceed**.
3.  Copy the key and save it for later.

    &gt; **Note:**
&gt; NoteYou must generate a new key if you did not save.

4. Click **Close**.

<details>

<summary>Settings in AWS Management Console</summary>

Configure the settings in the AWS Management Console to integrate with Cortex Cloud:

1. Log in to the [AWS Management Console](https://aws.amazon.com/console/).
2. In AWS Management Console, navigate to **API Gateway**.
   1. Expand the left-hand menu of the API project.
   2. Go to **Settings** → **Logging** and click **Edit**. Verify that the **CloudWatch log role ARN** is filled.
   3. Click **Stages** and from **Stages**, select the relevant stage.
   4. From **Logs and Tracing**, click **Edit** and configure the following:
      * **CloudWatch Logs**: Select **Errors and info logs**
      * Select **Data tracing**
      * Select **Detailed metrics**
   5.  Click **Save**.

       This creates a unique log group inside CloudWatch.
3. Open CloudWatch in another window by typing **CloudWatch** in the search bar.
   1.  Go to **Logs** → **Log groups** and search for the log group just created.

       The group name follows the following format: `“API-Gateway-Execution-Logs_<gw ID>/<stage name>”`
   2. Click the log group, and from the **Log group details**, copy the **ARN**.
4.  Return to **Edit logs and tracing**, go to **enable the custom access logging** , and paste the ARN without the \* in the **Access log destination ARN** field.

    Example 45.

    ARN: `arn:aws:logs:us-east-1:123456789012:log-group:API-Gateway-Execution-Logs_153tp249k2/Prod:*`

    Paste in **Access log destination ARN**: `arn:aws:logs:us-east-1:123456789012:log-group:API-Gateway-Execution-Logs_153tp249k2/Prod`
5.  In **Log format**, type the following and click **Save**:

    ```programlisting
    ($context.requestId)
    accountID: $context.accountId;
    requestTimeMs: $context.requestTimeEpoch;
    path: $context.path;
    region: us-east-2;
    apiID: $context.apiId;
    stage: $context.stage;
    extensionVersion: 1.0
    ```
6. Click **Create Firehose stream**.
   1. Configure the following:
      * **Source**: **Direct PUT**
      * **Destination**: **HTTP Endpoint**
      * **Firehose stream name**: Add a relevant name.
   2. In **Destination settings**, configure the following:
      * **HTTP endpoint URL** : Add the API URL from Cortex Cloud.
      * **Authentication**: Select **Use access key**.
      * **Access key**: Paste the generated token from **AWS API Gateway**.
      * **Content encoding**: Select **GZIP**.
   3. In **Backup settings**, configure the following:
      * **Source record backup in Amazon S3**: select **Failed date only**.
      * **S3 backup bucket**: select a bucket or enter a bucket URI.
   4.  Click **Create**.

       It takes up to 5 minutes for the stream to be activated.
7.  Refer to [Subscription filters with Amazon Data Firehose](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html#FirehoseExample). To create an IAM Role and provide CloudWatch with the appropriate permissions for the streaming, refer to steps 8-11.

    After the Data Firehose delivery stream is active and you have created the IAM role, you can create the CloudWatch Logs subscription filter. The subscription filter immediately starts the flow of real-time log data from the chosen log group to your Amazon Data Firehose delivery stream:

    ```programlisting
    aws logs put-subscription-filter \
        --log-group-name "<YOUR_LOG_GROUP_NAME>" \
        --filter-name "<any_filter_name>" \
        --filter-pattern "" \
        --destination-arn "arn:aws:firehose:region:123456789012:deliverystream/<YOUR_DELIVERY_STREAM>" \
        --role-arn "arn:aws:iam::<ACCOUNT_ID>:role/<YOUR_IAM_ROLE>"
    ```

    > **Note:**
> ImportantLeave `–filter-pattern` empty as displayed above.

    After you create the filter, go back to **Data Sources** → **AWS API Gateway** to see the logs starting to come in.

    > **Note:**
> NoteIf no logs are showing, send some API requests on Postman or CURL.

</details>

**Ingest Azure APIM**

> **Note:** ### Notice
>
> **Note:** Requires the Data Collection add-on.

Integrate Azure APIM with Cortex Cloud to start scanning its APIs for potential threats and vulnerabilities.

You need to set up a policy that enables you to customize the behavior of managed APIs. You can configure the sending of HTTP request/response data to Cortex Cloud. The data is saved and analyzed by API security modules, which provide information on the security risks associated with the APIs.

> **Note:** ### Note
>
> **Note:** Microsoft Azure APIM service must be running before starting to configure the integration.

**Settings in Cortex Cloud**

In Cortex Cloud, set up the **Azure API Management** data source to integrate with the Azure API Gateway.

1. From **Settings** → **Data Sources &amp; Integrations** , click **+ Add New**, search for **Azure API Management**, then hover over it and click **Add** or **Add Instance**.
2. In the **APIM Collector** wizard, enter a relevant name and then click **Create and Proceed**.
3.  Copy the key and paste it somewhere so that you can access it for later.

    If you forget to record the key and close the window, you must generate a new key and repeat this process.
4. Click **Close**.

<details>

<summary>Settings in Azure APIM policy</summary>

Configure an inbound and outbound policy to send HTTP traffic data of the APIs to Cortex Cloud. You can configure a policy for individual operations (endpoints) or all operations of a single API.

Follow the steps to configure the policy.

1. Log in to [Microsoft Azure](https://portal.azure.com/).
2. Go to **API Management services** and select the relevant service.
3.  From the left-hand menu, select APIs → Named values.

    > **Note:**
> NoteFrom the URL, save the UUID and the resource group - `/resource/subscriptions//resourceGroups/`.
> The UUID is the Azure account/subscription ID and the resource group, which is the group where the APIM Service is defined.

4.  Configure the settings in each of the sections. Follow the steps in the order they are listed.

    > **Note:**
> NoteUse the search to navigate to the specific section.

    **Named values**: Add the values:

    * cloud-account-id
      * **Type**: Plain
      * **Value**: The UUID you saved from the previous step.
    * cloud-resource-group
      * **Type**: Plain
      * **Value**: The resource group you saved from the previous step.
    * cortex-api-key
      * **Type**: Secret
      * **Value**: The token that you saved from data sources in Cortex.
    * cortex-api-url
      * **Type**: Plain
      * **Value**: The API URL from data sources in Cortex.
    * cortex-http-body-size-limit-bytes
      * **Type**: Plain
      *   **Value**: 131072

          > **Note:**
> Note131072 bytes = 128 KB. This value determines the size (in bytes) of request and response bodies to send to Cortex. Any bytes beyond this limit are truncated.

    **APIs**: From the left-hand menu, go to APIs → APIs.

    1. You can create a policy on a specific API or choose to create a policy on all APIs.
    2.  From **Inbound Processing**, click [image: code_bracket.png].

        The Policies screen opens. There are three sections:

        * `<inbound>`
        * `<backend>`
        * `<outbound>`

        The `<inbound>` includes the request before it's sent to the `<outbound>`. The parameters are saved before they're sent.

        Add the following inside the `<inbound>`:

        ```programlisting
         <!-- Save the request body and headers to be sent to Cortex. This should always be placed at the very beginning of the inbound element. -->
                <set-variable name="requestBody" value="@((context.Request?.Body?.As<string>(preserveContent: true)) ?? string.Empty)" />
                <set-variable name="requestHeaders" value="@(JsonConvert.SerializeObject(context.Request.Headers))" />
                <!-- End of setting variables for sending to Cortex -->
        ```

        > **Note:**
> NoteIf any other inbound policies should be added, they must be added after these elements.

        The `<outbound>` includes the request before it returns a response.

        Add the following inside the \<outbound> element, at the end, after the other child elements:

        ```programlisting
         <!-- Send data to Cortex. This should always be placed at the very end of the outbound element. -->
                <send-request mode="new" response-variable-name="mirrorMessage">
                    <set-url>{{cortex-api-url}}</set-url>
                    <set-method>POST</set-method>
                    <set-header name="Content-Type" exists-action="override">
                        <value>application/json</value>
                    </set-header>
                    <set-header name="Authorization" exists-action="override">
                        <value>{{cortex-api-key}}</value>
                    </set-header>
                   <set-body>@{
                                string requestBody = context.Variables.GetValueOrDefault<string>("requestBody");
                                string responseBody = context.Response.Body.As<string>(preserveContent: true);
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
                                    requestHeaders          = JsonConvert.DeserializeObject(context.Variables.GetValueOrDefault<string>("requestHeaders")),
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
                    </set-body>
                </send-request>
                <!-- End of sending data to Cortex -->
        ```

        > **Note:**
> ImportantIf you want to add additional data to the , add it at the start of the  code.

    3.  Click **Save**. Your APIM traffic collection is now configured.

        Request and response data for the configured endpoints are sent to Cortex Cloud for inspection by API security modules.
5. Go to **Azure API Management** data source to validate that data is ingested from Azure APIM.
6. Do the following to remove the integration of Azure APIM with Cortex Cloud:
   * Remove the snippets you added to the policies.
   * Remove the named values from the API service.
   * Delete the HTTP log collector from **Data Sources & Integrations** in Cortex.

</details>

**Ingest Apigee Proxy**

> **Note:** ### Notice
>
> **Note:** Requires the Data Collection add-on.

Integrate Apigee Proxy with Cortex Cloud to begin scanning the APIs for potential threats and vulnerabilities.

The integration uses the Apigee’s JavaScript (JS) policy, implemented within a shared flow and deployed as a pre-proxy and post-proxy flow-hook in selected environments. The JS policy is designed to capture both request and response data from all traffic entering and exiting the proxy.

**Settings in Cortex Cloud**

In Cortex Cloud, set up the **Apigee** data source to integrate with the Apigee Gateway.

1. From **Settings** → **Data Sources &amp; Integrations** , click **+Add New**, search for **Apigee**, then hover over it and click **Add** or **Add Instance**.
2. In the **Apigee Collector** wizard, enter a relevant name and then click **Create and Proceed**.
3.  Copy the key and paste it somewhere so that you can access it for later.

    If you forget to record the key and close the window, you must generate a new key and repeat this process.
4. Click the **Download Configuration Script** link to download the plugin, which you can then upload from the Apigee Gateway.
5. Click **Close**.

First, download the resource file and then select the method to set up the integration with Apigee.

<details>

<summary>Run an automated script to deploy configurations to Apigee</summary>

Use the script for full deployment (with or without connecting a flow hook).

> **Note:** ### Note
>
> **Note:** The steps include the prerequisites that run the automated script that deploys files and configurations to Apigee. For manual configuration, refer to the section Manual deployment.

1.  Edit `deploy.sh` and add values for the following:

| Variable | Description |
| --- | --- |
| PROJECT_ID | Google project ID where Apigee is provisioned. |
| ORG | Apigee organization. By default, this is the same as PROJECT_ID. |
| ENV | In Apigee, from the left-side menu, click **Environments** and copy the name of the environment you want to use. |
| TARGET_URL | Copy the URL for your Apigee Collector from the **Custom Collectors** page. For example, `https://api-{tenant external URL}/logs/v1/event.` |
| APIsec_API_KEY | Token generated from Cortex Cloud. |
2.  Check that the GCP user running the script has `IAM` permissions.

    ```programlisting
    apigee.resourcefiles.list
    apigee.resourcefiles.create
    apigee.resourcefiles.update
    apigee.sharedflows.get
    apigee.sharedflows.create
    apigee.deployments.create
    apigee.sharedflowrevisions.deploy
    apigee.flowhooks.attachSharedFlow
    apigee.keyvaluemaps.create
    apigee.keyvaluemaps.delete
    apigee.keyvaluemapentries.create
    ```
3.  Run the `deploy.sh` script:

    ```programlisting
    chmod +x
    ./deploy.sh
    ```
4.  Verify that the JavaScript policies have been added to the shared flows:

    Go to **Apigee** → **Proxy development** → **Shared Flows** and check that the following policies have been added.

    * `sf-api-sec-extension-postflow`
    * `sf-api-sec-extension-preflow`
5.  Validate data ingestion:

    Send a request to the gateway and go to **Apigee** data source to validate that the data has been received from Apigee.
6. (Optional) Exclude unwanted domains from being tracked by APIsec:
   1. Uncomment: DOMAIN_EXCLUSION_LIST.
   2. Add the domains to exclude.
   3.  Edit `deploy.sh` and set the following variables:

       ```programlisting
       export DOMAIN_EXCLUSION_LIST="domain1,domain2"
       ```
7. Discontinue the integration:
   1.  Edit `undeploy.sh`:

       ```programlisting
       export PROJECT_ID=example-project-id
       export ORG=$PROJECT_ID
       export ENVIRONMENT=example-env
       ```
   2.  Run the undeploy.sh script:

       ```programlisting
       chmod +x
       ./undeploy.sh
       ```

       Go to **Apigee** → **Proxy development** → **Shared Flows** and check that the following policies have been removed.

       * `sf-api-sec-extension-postflow`
       * `sf-api-sec-extension-preflow`

</details>

<details>

<summary>Configure Apigee's JavaScript for manual deployment</summary>

You can customize the shared flow and apply it to an existing flow hook (pre-proxy, post-proxy).

Set up Apigee's JavaScript policy to send Apigee Collector's API data to Cortex Cloud.

> **Note:** ### Note
>
> **Note:** If you have an existing hookand would like to integrate with the shared flow, run the `deploy.sh` script, and select `n`' and exit at the prompt to create a new hook. Refer to the section Connect to existing hook.

1. Edit `panw-api-sec-extension-configuration.properties` file:
   * Enter the `targetUrl` and `projectID`.
   * You can update 127KB of `maxBodyInspectionSizeKB`.
   *   For domain exclusion, uncomment the line and add the URL to exclude.

       ```programlisting
       targetUrl=<Cortex collector url>
       projectID=<GCP project id of apigee>
       maxBodyInspectionSizeKB=127 // This is default 
       and can be modified if needed.
       commonBinaryContentType=audio/,video/,image/,
       application/octet-stream,application/ogg,application/
       pdf,application/zip,application/gzip,application/
       vnd.rar,application/x-7z-compressed
       #domainExclusionList=example.com,example2.com/shopping
       ```
2. Upload the edited `property set`:
   1.  Get a token to upload updates via an API request. For more information, refer to [property sets](https://cloud.google.com/apigee/docs/api-platform/cache/property-sets).

       Input:

       ```programlisting
       gcloud config config-helper --force-auth-refresh --format
       ```

       Output:

       ```programlisting
       configuration:
         active_configuration: 
         properties:
           compute:
             region: 
             zone:     
       core:
             account: 
             disable_usage_reporting: 
             project: 
       credential:
         access_token: <Copy this value>
         id_token: 
         token_expiry: 
       sentinels:
         config_sentinel: 
       ```
   2. Copy the `<access_token>` value from the output.
3.  Upload the `property set` to Apigee:

    ```programlisting
    curl --silent -X GET \
      "https://apigee.googleapis.com/v1/organizations/<ORG>/environments/<ENVIRONMENT>/resourcefiles/properties" \
      -H "Authorization: Bearer <access_token from above>"
    ```
4.  Generate Key Value Map (KVM), which stores the Cortex API key that's encrypted

    ```programlisting
    curl --silent -X POST \
      "https://apigee.googleapis.com/v1/organizations/<ORG>/environments/<ENVIRONMENT>/keyvaluemaps" \
      -H "Authorization: Bearer <access_token from above>" \
      -H "Content-Type: application/json" \
      --data-raw '{"name": "'"APISec-KVM"'", "encrypted": true}'
    ```
