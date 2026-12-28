---
description: Ingest logs and data from Google Cloud Pub/Sub into Cortex XDR.
tags:
  - cortex-xdr
---

# Ingest logs and data from a GCP Pub/Sub

{% hint style="info" %}
**License**

Requires the Data Collection add-on.
{% endhint %}

If you use the Pub/Sub messaging service from Google Cloud Platform (GCP), you can send logs and data from your GCP instance to Cortex XDR. Data from GCP is then searchable in Cortex XDR to provide additional information and context to your investigations using the GCP Cortex Query Language (XQL) dataset, which is dependent on the type of GCP logs collected. For example queries, refer to the in-app XQL Library. You can configure a Google Cloud Platform collector to receive generic, flow, audit, or Google Cloud DNS logs. When configuring generic logs, you can receive logs in a Raw, JSON, CEF, LEEF, Cisco, or Corelight format.

{% hint style="info" %}
**Note**

As per design, Cortex XDR does not support storage notifications for the Pub/Sub integration.
{% endhint %}

You can also configure Cortex XDR to normalize different GCP logs as part of the enhanced cloud protection, which you can query with XQL Search using the applicable dataset. Cortex XDR can also generate Cortex XDR issues (Analytics, IOC, BIOC, and Correlation Rules), when relevant, from GCP logs. While Correlation Rules issues are generated on non-normalized and normalized logs, Analytics, IOC, and BIOC issues are only raised on normalized logs.

Enhanced cloud protection provides the following:

* Normalization of cloud logs
* Cloud logs stitching
* Enrichment with cloud data
* Detection based on cloud analytics
* Cloud-tailored investigations

The following table lists the GCP log types and the XQL datasets you can use to query them in XQL Search:

| GCP log type                                                    | Dataset                                                                                                                                                                                                                                                                                                                                                                                    | Dataset with normalized data                                                                                                                                                                                  |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Audit logs, including Google Kubernetes Engine (GKE) audit logs | `google_cloud_logging_raw`                                                                                                                                                                                                                                                                                                                                                                 | `cloud_audit_logs`                                                                                                                                                                                            |
| Generic logs                                                    | <p>Log Format types:</p><ul><li><strong>CEF</strong> or <strong>LEEF</strong>: Automatically detected from either the logs or the user's input in the User Interface.</li><li><strong>Cisco</strong>: <code>cisco_asa_raw</code></li><li><strong>Corelight</strong>: <code>corelight_zeek_raw</code></li><li><strong>JSON or Raw</strong>: <code>google_cloud_logging_raw</code></li></ul> | N/A                                                                                                                                                                                                           |
| Google Cloud DNS logs                                           | `google_dns_raw`                                                                                                                                                                                                                                                                                                                                                                           | `xdr_data`: Once configured, Cortex XDR ingests Google Cloud DNS logs as network connection stories, which you can query with XQL Search using the `xdr_data` dataset with the preset called `network_story`. |
| Network flow logs                                               | `google_cloud_logging_raw`                                                                                                                                                                                                                                                                                                                                                                 | `xdr_data`: Once configured, Cortex XDR ingests network flow logs as network connection stories, which you can query with XQL Search using the `xdr_data` dataset with the preset called `network_story`.     |

{% hint style="info" %}
**Note**

When collecting flow logs, we recommend that you include GKE annotations in your logs, which enable you to view the names of the containers that communicated with each other. GKE annotations are only included in logs if appended manually using the custom metadata configuration in GCP. For more information, see [VPC Flow Logs Overview](https://cloud.google.com/vpc/docs/flow-logs#customizing_metadata_fields). In addition, to customize metadata fields, you must use the gcloud command-line interface or the API. For more information, see [Using VPC Flow Logs](https://cloud.google.com/vpc/docs/using-flow-logs#enabling_vpc_flow_logging_for_an_existing_subnet).
{% endhint %}

## How to set up log collection

Setting up log collection from GCP has two parts:

1. **In GCP**, set up log forwarding to a Pub/Sub topic, create a pull subscription for the topic, and create a service account with a JSON authentication key. You can do this using either the GCP web interface or the GCP cloud shell terminal:
   * [Set up log forwarding using the GCP web interface](#set-up-log-forwarding-using-the-gcp-web-interface)
   * [Set up log forwarding using the GCP cloud shell terminal](#set-up-log-forwarding-using-the-gcp-cloud-shell-terminal)
2. **In Cortex XDR**, [configure the Google Cloud Platform data collector](#configure-the-google-cloud-platform-data-collector-in-cortex-xdr) using the subscription name and the JSON key file from GCP.

After you set up log collection, Cortex XDR immediately begins receiving new logs and data from GCP.

### Set up log forwarding using the GCP web interface

1. Log in to the Google Cloud console.
2. Create a logging sink that forwards logs to a new Pub/Sub topic.
   1. Select **Logging → Log Router**, and then click **Create Sink**.
   2. Enter a descriptive **Sink name**, and then click **Next**.
   3. For the **Sink service**, select **Cloud Pub/Sub topic**.
   4. Under **Select a Cloud Pub/Sub topic**, select **Create a topic**, enter a descriptive **Topic ID** that identifies the topic's purpose for Cortex XDR, and then click **Create**.
   5. (Optional) To forward only specific types of data, define an inclusion filter.
   6. Click **Create Sink**.
3. Create a subscription for your Pub/Sub topic.
   1. Select **Pub/Sub → Topics**, and then select the topic you created in the previous step.
   2. Click **Create subscription**.
   3. Enter a unique **Subscription ID**.
   4. Select **Pull** as the **Delivery type**.
   5. Click **Create**.
   6. In the subscription details, note or copy the **Subscription name**. You need it when you configure the data collector in Cortex XDR.
4. Create a service account and authentication key. Cortex XDR uses the key to authenticate with the subscription service.
   1. Select **IAM & Admin → Service Accounts**, and then click **Create Service Account**.
   2. Enter a **Service account name**, and then click **Create and continue**.
   3. Select the **Pub/Sub → Pub/Sub Subscriber** role, and then click **Continue → Done**.
   4. Locate the service account by name. Use the filters to refine the results, if needed.
   5. In the row for the service account, click the **Actions** menu (three dots), and then select **Manage keys**.
   6. Click **Add key → Create new key**, select **JSON** as the key type, and then click **Create**. The JSON key file downloads automatically.
5. [Configure the Google Cloud Platform data collector in Cortex XDR](#configure-the-google-cloud-platform-data-collector-in-cortex-xdr).

### Set up log forwarding using the GCP cloud shell terminal

1.  Launch the GCP cloud shell terminal, or use your preferred shell with the gcloud CLI installed.

    To open the cloud shell in the Google Cloud console, click the **Activate Cloud Shell** icon in the top toolbar.

    ![The Activate Cloud Shell icon in the Google Cloud console toolbar, and the Cloud Shell terminal that opens.](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-d121d98d6798f339251b318b3918874359662941%2F68be54179344660c23cb62b98814706141121a520ab7ee71ca8b0ac453b59686.png?alt=media)
2.  Define your project ID.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">gcloud config set project &#x3C;PROJECT_ID>
    </code></pre>
3.  Create a Pub/Sub topic.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">gcloud pubsub topics create &#x3C;TOPIC_NAME>
    </code></pre>
4.  Create a pull subscription for the topic.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">gcloud pubsub subscriptions create &#x3C;SUBSCRIPTION_NAME> --topic=&#x3C;TOPIC_NAME>
    </code></pre>

    Note the subscription name. You need it when you configure the data collector in Cortex XDR.
5.  Create a logging sink that forwards logs to the topic.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">gcloud logging sinks create &#x3C;SINK_NAME> pubsub.googleapis.com/projects/&#x3C;PROJECT_ID>/topics/&#x3C;TOPIC_NAME>
    </code></pre>

    (Optional) To forward only specific logs, add `--log-filter=<LOG_FILTER>` to the command.

    If the sink is created successfully, the output includes the sink's service account, which you need in the next step:

    <pre data-overflow="wrap"><code>Created [https://logging.googleapis.com/v2/projects/&#x3C;PROJECT_ID>/sinks/&#x3C;SINK_NAME>].
    Please remember to grant `serviceAccount:&#x3C;LOGS_SINK_SERVICE_ACCOUNT>` the Pub/Sub Publisher role on the topic.
    More information about sinks can be found at https://cloud.google.com/logging/docs/export/configure_export
    </code></pre>
6.  Grant the sink's service account permission to publish to the topic, using the `serviceAccount` value from the previous step.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">gcloud pubsub topics add-iam-policy-binding &#x3C;TOPIC_NAME> --member=serviceAccount:&#x3C;LOGS_SINK_SERVICE_ACCOUNT> --role=roles/pubsub.publisher
    </code></pre>

    If you didn't note the service account, you can display it with `gcloud logging sinks describe <SINK_NAME> --format="value(writerIdentity)"`.
7.  Create a service account for Cortex XDR, for example with the name `cortex-xdr-sa` and the display name `Cortex XDR Service Account`.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">gcloud iam service-accounts create &#x3C;SERVICE_ACCOUNT> --description="&#x3C;DESCRIPTION>" --display-name="&#x3C;DISPLAY_NAME>"
    </code></pre>
8.  Grant the service account the Pub/Sub Subscriber role on the subscription.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">gcloud pubsub subscriptions add-iam-policy-binding &#x3C;SUBSCRIPTION_NAME> --member=serviceAccount:&#x3C;SERVICE_ACCOUNT>@&#x3C;PROJECT_ID>.iam.gserviceaccount.com --role=roles/pubsub.subscriber
    </code></pre>
9.  Create a JSON key for the service account. Cortex XDR uses the key to authenticate with the GCP service. For `<OUTPUT_FILE>`, specify the file path and a file name with a `.json` extension.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">gcloud iam service-accounts keys create &#x3C;OUTPUT_FILE> --iam-account=&#x3C;SERVICE_ACCOUNT>@&#x3C;PROJECT_ID>.iam.gserviceaccount.com
    </code></pre>
10. [Configure the Google Cloud Platform data collector in Cortex XDR](#configure-the-google-cloud-platform-data-collector-in-cortex-xdr).

### Configure the Google Cloud Platform data collector in Cortex XDR

Before you begin, make sure you have the subscription name and the JSON key file from GCP.

1. Navigate to **Settings → Data Sources & Integrations**.
2. On the **Data Sources & Integrations** page, click **+ Add New**, search for **Google Cloud Platform**, then hover over it and click **Add**.
3. Specify the **Subscription Name**.
4. Browse to the **JSON** file containing the authentication key for the service account.
5. Select the **Log Type**, and configure its settings. The settings displayed depend on the log type you select. For details, see [Log type settings](#log-type-settings).
6. Test the provided settings and, if successful, **Enable** log collection.

After Cortex XDR begins receiving information from the GCP Pub/Sub service, you can use XQL Search to query the data.

{% hint style="info" %}
**Note**

If you encounter errors while enabling this integration due to VPC Service Controls (VPC SC) in your Google Cloud organization, configure the required ingress rules. For detailed technical guidance, contact our [Customer Support team](https://support.paloaltonetworks.com/Support/Index).
{% endhint %}

#### Log type settings

##### Flow or Audit Logs

* **Normalize and enrich flow and audit logs**: (Optional, selected by default) Normalizes and enriches the logs as part of the enhanced cloud protection. Cortex XDR ingests normalized network flow logs as network connection stories, which you can query in the `xdr_data` dataset with the `network_story` preset, and normalized audit logs in the `cloud_audit_logs` dataset.
* The **Vendor** is set to **Google** and the **Product** to **Cloud Logging**, and aren't configurable. All flow and audit log data, whether normalized or not, can be queried in the `google_cloud_logging_raw` dataset.

##### Generic

*   **Log Format**: Select **Raw**, **JSON**, **CEF**, **LEEF**, **Cisco**, or **Corelight**. The format determines the default vendor, product, and dataset:

    | Log Format | Vendor and Product                                         | Dataset                                        |
    | ---------- | ---------------------------------------------------------- | ---------------------------------------------- |
    | CEF, LEEF  | **Auto-Detect** by default. See the note below.            | Based on the vendor and product                |
    | Cisco      | **Cisco** and **ASA**. Not configurable.                   | `cisco_asa_raw`                                |
    | Corelight  | **Corelight** and **Zeek**. Not configurable.              | `corelight_zeek_raw`                           |
    | Raw, JSON  | **Google** and **Cloud Logging** by default. Configurable. | `google_cloud_logging_raw` (with the defaults) |
* **Vendor** and **Product**: (Optional) Specify a vendor and product name for the GCP generic data collection. Cortex XDR uses them to name the dataset `<Vendor>_<Product>_raw`, which it creates as soon as it begins receiving logs.
* **Multiline Parsing Regex**: (Optional, Raw format only) The regular expression that identifies where a multiline event starts. When a new event begins, the previous one is assumed to have ended. Cortex XDR supports logs in single-line or multiline format. For the JSON format, multiline logs are collected automatically. For the Raw format, you must define this regex to collect multiline logs.

{% hint style="info" %}
**Note**

For a Log Format set to CEF or LEEF, Cortex XDR reads events row by row to look for the Vendor and Product configured in the logs. When the values are populated in the event log row, Cortex XDR uses these values even if you specified a value in the Vendor and Product fields in the GCP data collector settings. When the values are blank in the event log row, Cortex XDR uses the Vendor and Product that you specified in the GCP data collector settings. If you did not specify a Vendor or Product in the GCP data collector settings, and the values are blank in the event log row, the values for both fields are set to unknown.
{% endhint %}

##### Google Cloud DNS

* **Normalize DNS logs**: (Optional, selected by default) Normalizes the logs as part of the enhanced cloud protection. Cortex XDR ingests normalized Google Cloud DNS logs as network connection stories, which you can query in the `xdr_data` dataset with the `network_story` preset.
* The **Vendor** is set to **Google** and the **Product** to **DNS**, and aren't configurable. All Google Cloud DNS logs, whether normalized or not, can be queried in the `google_dns_raw` dataset.
