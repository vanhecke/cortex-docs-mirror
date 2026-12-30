# Secure your API landscape

Path: Cortex XDR Documentation > Protect your endpoints > Web and API Security (WAAS) > Secure your API landscape
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/web-and-api-security-waas/secure-your-api-landscape
Products: cortex-xdr
Summary: Discover, assess, monitor, and protect API traffic, endpoints, and specifications in Cortex XDR.
Part: 6 of 8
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

    If there's an error when creating the KVM because of an existing name, delete the KVM and recreate.

    ```programlisting
    curl --silent -X DELETE \
      "https://apigee.googleapis.com/v1/organizations/<ORG>/environments/<ENVIRONMENT>/keyvaluemaps/$APISEC_KVM_NAME" \
      -H "Authorization: Bearer <access_token from above>"
    ```

    Add the Cortex API key entry to the created KVM.

    ```programlisting
    curl --silent -X POST \
      "https://apigee.googleapis.com/v1/organizations/<ORG>/environments/<ENVIRONMENT>/keyvaluemaps/$APISEC_KVM_NAME/entries" \
      -H "Authorization: Bearer <access_token from above>" \
      -H "Content-Type: application/json" \
      --data-raw '{"name": "api-key","value": "'"<Generated key from cortex env>"'"}'
    ```
5.  Upload the shared flows:

    **Shared flows**:

    * `sf-api-sec-extension-postflow`
    * `sf-api-sec-extension-preflow`

    **Upload**

    Replace the `<sf>` with the shared flows:

    ```programlisting
    curl --silent -X POST \
      --data-binary "<sf>.zip" \
      -H "Content-Type: application/octet-stream" \
      -H "Authorization: Bearer <access_token from above>" \
      "https://apigee.googleapis.com/v1/organizations/$ORG/sharedflows?action=import&name=<sf>"
    ```

    **Deploy**

    Input:

    ```programlisting
    curl --silent -X GET \
      "https://apigee.googleapis.com/v1/organizations/<ORG>/sharedflows/<sf>" \
      -H "Authorization: Bearer <access_token from above>"
    ```

    Output:

    ```programlisting
    {
      "metaData": {
        "createdAt": "1736952161610",
        "lastModifiedAt": "1736952161610",
        "subType": "SharedFlow"
      },
      "name": "sf-api-sec-extension-postflow",
      "revision": [
        "1"
      ],
      "latestRevisionId": "1"
    }
    ```

    The `revision` array lists the shared flow's revision numbers. Use the latest one as `<REVISION>` in the next step.
6.  Deploy `<sf>`:

    ```programlisting
    curl --silent -X POST \
      -H "Authorization: Bearer <access_token from above>" \
      "https://apigee.googleapis.com/v1/organizations/$ORG/environments/<ENVIRONMENT>/sharedflows/$sf/revisions/<REVISION>/deployments?override=true"
    ```
7.  Verify API security shared flows were created:

    Go to **Apigee** → **Proxy development** → **Shared Flows** and check that the following policies have been added.

    * `sf-api-sec-extension-postflow`
    * `sf-api-sec-extension-preflow`

</details>

**Connect to an existing hook**

Follow the steps if you have an existing hook and would like to integrate with a shared flow.

1. Check for existing flow hooks.
   1. Go to **Apigee** → **Management** → **Environments** and select the environment to hook the shared flow.
   2. In the **Flow Hooks** tab, select the relevant flow hook.
2.  Configure policy for shared flow to the existing hook.

    1.  Go to **Apigee** → **Proxy development** → **Shared Flows** and select the flow hook from the relevant environment.

        &gt; **Note:**
&gt; NoteStart with the hook in pre-proxy.

    2. From the **Develop** tab, expand **Policies** and select **Flow Callout**.
    3. Enter a meaningful name and select the **Sharedflow**: `sf-api-sec-extension-preflow` , and then click **Create**.
    4. From the **Develop** tab, select **Shared flows** and expand **Default**.
    5. From **Select policy**, select **Select existing policy**, and select the policy just created and then click **Add**.
    6. Repeat the previous steps for the post-proxy hook. Select the **Sharedflow**: `sf-api-sec-extension-postflow`.
    7. Click **Save and Deploy**.

    The steps automatically run without linking to the hooks.

    &gt; **Note:**
&gt; ImportantThis should only be done when there are already existing hooks, and API security shared flows can't be hooked as a standalone. Run the deployment script, but skip step 9 by passing `n`. This step publishes API security shared flows to the desired Apigee environment without setting them to flow hooks.

3. Limitations:
   *   The API security extension deployment scripts currently do not support archive-deployment Apigee environments. Refer to [Manage archive deployment](https://cloud.google.com/apigee/docs/api-platform/deploy/manage-archive-deployments) for more information.

       &gt; **Note:**
&gt; NoteArchive deployments are currently in preview and are subject to change.

   * The API security extension for Apigee relies on flow-hooks, which are available only with Intermediate or Comprehensive Apigee Environment types. Refer to [Environments](https://cloud.google.com/apigee/docs/api-platform/fundamentals/environments-overview#environment-types) for more information.
   * For requests/responses with binary payloads, the binary payload is not sent to the collector for analysis; only the metadata (for example, HTTP headers, query parameters, etc.) is sent.

**Ingest Kong**

> **Note:** ### Notice
>
> **Note:** Requires the Data Collection add-on.

Integrate Kong with Cortex XDR to start scanning its APIs for potential threats and vulnerabilities.

You need to integrate a dedicated Kong HTTP log plugin. This plugin enables seamless traffic ingestion from your Kong API gateway to Cortex XDR, allowing for comprehensive security measures such as OWASP Top-10, bot detection, access control, and more.

**Settings in Cortex XDR**

In Cortex XDR, set up the **Kong** data source to integrate with the Kong API Gateway.

1. From **Settings** → **Data Sources &amp; Integrations**, click **+ Add New**, search for **Kong**, then hover over it and click **Add** or **Add Instance**.
2. In the **Kong Collector** wizard, enter a relevant name and then click **Create and Proceed**.
3.  Copy the key and paste it somewhere so that you can access it later.

    If you forget to record the key and close the window, you must generate a new key and repeat this process.
4. Click the **Download Custom Plugin** link to download the plugin, which you can then upload from the Kong API Gateway.
5. Click **Close**.

Follow the steps to integrate Kong's API gateway with Cortex XDR.

**Download the Cortex custom plugin**

Download the custom plugin gzip file. The file includes the `handler.lua`, `utils.lua`, and `schema.lua` files that make up the custom plugin.

&gt; **Note:** ### Note
&gt;
&gt; **Note:** Contact support to obtain the custom plugin file.

<details>

<summary>Provision Kong API gateway with the custom plugin</summary>

To deploy the custom plugin, refer to the Kong API documentation online:

* [Kong Gateway](https://docs.konghq.com/gateway/latest/plugin-development/distribution/)
* [Kong Konnect](https://docs.konghq.com/konnect/gateway-manager/plugins/add-custom-plugin/)
* [Kong Ingress Controller](https://docs.konghq.com/kubernetes-ingress-controller/latest/plugins/custom/)

Example 92. Kong as docker container

1.  Add the plugin by mounting the plugin directory, adding it to the `Lua` package path variable, and then adding the plugin name to Kong’s plugin list variable.

    This can be done by passing the following arguments to the `docker run` command, assuming `./plugin_directory/kong` is the directory containing the `plugins/panw-apisec-http-log/ directory`.

    ```programlisting
    -v "./plugin_directory/kong:/tmp/custom_plugins/kong" \
    -e "KONG_LUA_PACKAGE_PATH=/tmp/custom_plugins/?.lua;;" \
    -e "KONG_PLUGINS=bundled,panw-apisec-http-log"
    ```

    You may want to adjust the size of the nginx body buffer which is used by Kong internally. This size sets the upper limit on the amount of HTTP body bytes that can be mirrored by the plugin. By default, this value is 8192 bytes (8 KB). To change it, another argument can be passed to the docker - for example, setting it to 128 KB:

    ```programlisting
    -e "KONG_NGINX_HTTP_CLIENT_BODY_BUFFER_SIZE=128k"
    ```

See [https://nginx.org/en/docs/syntax.html](https://nginx.org/en/docs/syntax.html) for information on the allowed values of this variable.

```
<div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h2>Important</h2><p>The size of the buffer must be equal or larger than the <strong>max body size</strong> setting in the plugin configuration, on every data plane node.</p></div>
```

2\. To verify that the plugin is installed, query Kong’s Admin API using the following command:

````
```programlisting
curl admin-api-hostname:8001 | jq .configuration.loaded_plugins.'"panw-apisec-http-log"'
```

This prints **true** to the terminal if the plugin is loaded into the Kong instance.
````

</details>

**Add and configure the custom plugin**

Add and configure the plugin.

1. From the Kong Manager menu, go to **Plugins**.
2. From the **Plugins** page, scroll down to the **Custom Plugins** section.
3.  Select **panw-apisec-http-log** and click **Edit** to configure the panw-apisec-http-log plugin settings.

| Configuration | Description | Example |
| --- | --- | --- |
| Protocols | The request protocols the plugin will be applied to. | Either http, https, or both |
| Cloud Context | Cloud context, such as AWS Account ID, GCP Project ID, Azure Subscription or an appropriate value for on-prem. | 987654321000 |
| Cloud Provider | Cloud provider where Kong API Gateway is installed. | AWS. |
| Cloud Region | Cloud region. | us-east-2 |
| Cloud API Key | The collector authorization key provided by the Cortex platform. |  |
| HTTP Endpoint | The Cortex collector's endpoint URL. |  |
4.  Click the **View Advanced Parameters** to configure optional settings.

    &gt; **Note:**
&gt; NoteThe queue parameters can be updated to change when the plugin mirrors data to Cortex.

| Configuration | Description | Example |
| --- | --- | --- |
| Instance Name | A custom name for this plugin instance. This is useful when applying different instances to different scopes. | Empty |
| Tags | An optional set of strings for grouping and filtering, |  |
&gt; **Note:**
&gt; Use commas to separate tags.
                             | Empty                                                           |
    | Keepalive                  | An optional value in milliseconds that defines how long an idle connection will live before being closed.                                                                                                                                         | 60000 (60 seconds)                                              |
    | Timeout                    | An optional timeout in milliseconds when sending data to Cortex.                                                                                                                                                                                  | 10000 (10 seconds)                                              |
    | Max body size              | The maximum body size to mirror in bytes (for example: 1024 is 1KB). Any bytes beyond this size are omitted from the request and response bodies. Must be &lt;= 4 MB and &lt;= the value of Kong's **nginx_http_client_body_buffer_size** setting. | 131072 (128 KB), or the nginx body buffer size if it’s smaller. |
    | Queue Concurrency Limit    | The number of queue delivery timers. -1 indicates unlimited.                                                                                                                                                                                      | 1                                                               |
    | Queue.Initial Retry Delay  | Time in seconds before the initial retry is made for a failing batch.                                                                                                                                                                             | 0.01 (10 milliseconds)                                          |
    | Queue.Max Batch Size       | Maximum number of entries that can be processed at a time.                                                                                                                                                                                        | 1                                                               |
    | Queue.Max Bytes            | Maximum number of bytes that can be waiting in a queue, requires string content                                                                                                                                                                   | Unlimited                                                       |
    | Queue.Max Coalescing Delay | Maximum number of (fractional) seconds to elapse after the first entry was queued before the queue starts calling the handler.                                                                                                                    | 1                                                               |
    | Queue.Max Entries          | Maximum number of entries that can be waiting in the queue.                                                                                                                                                                                       | 10000                                                           |
    | Queue.Max Retry Delay      | Maximum time in seconds between retries, caps exponential backoff.                                                                                                                                                                                | 60                                                              |
    | Queue.Max Retry Time       | Time in seconds before the queue gives up calling a failed handler for a batch.                                                                                                                                                                   | 60                                                              |
5. Go to **Kong** data source to validate that data is ingested from the Kong API Gateway.

**Limitations**

* The plugin supports HTTP and HTTP/S protocols.
* The plugin supports Kong API Gateway version 3.4.x and above.
* The nginx body buffer size on each data plane node must be equal or larger than the **max body size** setting.
* Request and response bodies will not be mirrored if their size exceeds the nginx body buffer size. When this occurs, it is indicated in the metadata that is sent to Cortex along with the HTTP transaction data.
* The mirrored response body is the body returned from the upstream service. This means that changes made to the response body by other plugins, is not reflected in the mirrored data.

**Ingest F5**

> **Note:** ### Notice
>
> **Note:** Requires the Data Collection add-on.

Integrate F5 with Cortex XDR to start scanning its APIs for potential threats and vulnerabilities.

You need to integrate a dedicated F5 log plugin. This plugin enables seamless traffic ingestion from your F5 gateway to Cortex XDR, allowing for comprehensive security measures such as OWASP Top-10, bot detection, access control, and more.

**Settings in Cortex XDR**

In Cortex XDR, set up the **F5** data source to integrate with the F5 API Gateway.

1. From **Settings** → **Data Sources &amp; Integrations** , click **+ Add New**, search for **F5 BIG-IP LTM** , then hover over it and click **Add** or **Add Instance**.
2. In the **F5 BIG-IP LTM Collector** wizard, enter a relevant name and then click **Create and Proceed**.
3.  Copy the key and paste it somewhere so that you can access it for later.

    If you forget to record the key and close the window, you must generate a new key and repeat this process.
4. Click the **Download iRules LX Plugin** link to download the plugin to upload it from the F5 Gateway.
5. Click **Close**.

<details>

<summary>Settings in F5 BIG-IP LTM</summary>

1. Log in to your F5 environment.
2.  Verify that the following is configured:

    Navigate to **System** → **Resource Provisioning** and enable **iRules Language Extensions (iRulesLX)** . Check **Provisioning** and set to **Nominal**.
3.  Navigate to **Local Traffic** → **iRules** → **LX Workspaces** and follow the steps under the relevant tab:

    **LX Workspaces**:

    *   Click **Import**. In the **General Properties** page, enter a **Name** and for **Source**, select **apisec_bigip_plugin_tar.gz** .

        > **Note:**
> NoteExtract the files from the F5 plugin to a folder before selecting to upload to F5.

    * In the **General Properties** page, enter:
      * **Name**: Enter the name **panw_apisec_workspace**.
      * **Source**: Select **apisec_bigip_plugin_tar.gz**.
    * Select **Import** to import the plugin.

    **LX Plugins**:

    * Click **Create**.
    * In the **General Properties** page, enter:
      * **Name**: Enter **panw_apisec_plugin**.
      * **From Workspace**: Select **panw_apisec_workspace**.
    * Click **Finished**.
4. Navigate to **System** → **File Management** → **Data Group File List** → **Import**.
   * From **File Name**, select the **panw_apisec_config.txt** file that was extracted from the zip that was downloaded from Cortex XDR.
   * In the **Name** field, select **Create New** and enter **panw_apisec_config**.
   * From **File Contents**, select **String**.
   * For **Data Group Name**, enter **panw_apisec_config**.
   * Click **Import**.
5. Navigate to **System** → **File Management** → **Data Group File List**.
   * Click **panw_apisec_config**.
   *   In **Definition**, fill in the values for the following:

       ```
       "context_account_id" := "",
       "context_provider" := "",
       "context_region" := "",
       "cortex_collector_key" := "",
       "cortex_collector_url" := "",
       ```

       * Paste the F5 VIG-IP LTM Collector key you copied from Cortex XDR in the `"cortex_collector_key"`.
       *   From Cortex XDR, go to **Data Sources & Integrations** and from **F5 BIG_IP LTM** , copy the API URL and paste it in the `"cortex_collector_url"`.

           [image: F5_data_source.png]
       *   The `context_account_id`, `context_provider`, and `context_region` depend on the cloud environment. In this instance, AWS is the example:

           > **Note:**
> Note- The provider for `"context_provider"` should always be uppercase.
> - Supported providers: AWS, GCP, Azure, On-prem.

           ```
           "context_account_id" := "12345",
           "context_provider" := "AWS",
           "context_region" := "us-east-2",
           "cortex_collector_key" := "collector key",
           "cortex_collector_url" := "API URL",
           ```
       * Click **Update**.
6. Navigate to **Local Traffic** → **Virtual Servers** → **Virtual Server List** . The virtual server functions as an API Gateway, handling all incoming and outgoing requests and responses, then forwarding that data to the Cortex XDR collector.
   * From the virtual server that serves as the gateway, click **Edit**.
   * In the **Resources** tab, under **iRules**, click **Manage**.
   *   From the **Available** list, navigate to **/Common/panw_apisec_plugin** and select **panw_apisec_data_collection** and **panw_apisec_set_ssl_data** , and then click the left arrow button to move them to the **Enabled** list.

       > **Note:**
> NoteSelect **panw_apisec_set_ssl_data** only if your client SSL profile is enabled.