---
description: >-
  Save your ingested, parsed data in an external location by exporting your
  event logs to a temporary GCP storage bucket.
tags:
  - cortex-xdr
---

# Manage Event Forwarding

{% hint style="warning" %}
Currently, Event Forwarding via Google Pub/Sub is not supported for third-party destinations that require subscription discovery permissions, such as Splunk, Cribl, or Security Onion. These solutions typically require additional Google Cloud permissions, such as `pubsub.subscriptions.get`, that are not provided by the default Cortex XSIAM service account role. Before configuring event forwarding, verify if your destination requires subscription discovery or specific metadata parameters that exceed the standard **Pub/Sub Subscriber** role.
{% endhint %}

{% hint style="info" %}
### Prerequisite

Event Forwarding requires **View/Edit** RBAC permissions for **Data Management** (under **Configurations** → **Data Management**), which are the same permissions required for Parsing Rules, Data Model Rules, and Dataset Management.
{% endhint %}

You can save your ingested, parsed data in an external location by exporting your event logs to a temporary storage bucket on Google Cloud Platform (GCP).

{% hint style="info" %}
### Note

After exporting logs, you can download them from GCP for up to 14 days. The Pub/Sub subscription messages are available for 7 days.
{% endhint %}

Event forwarding has the following purposes:

* Compliance: You may have specific compliance requirements to retain logs in a separate, secure environment for long-term storage or auditing purposes.
* Long-term archive: The core function is to export the event logs that the tenant has ingested and parsed to a storage location outside of the XSIAM tenant. This provides you with a copy of the normalized and processed data.
* External analytics: Download the exported event logs for use in other security tools, data analysis platforms, or for offline forensic investigation.

You can forward the following events to GCP:

*   Endpoints Event Forwarding

    Forwards raw, high-fidelity security telemetry collected by EDR, including data from endpoints through the XDR Agent and cloud workloads (VMs, containers, or third-party EDRs). The exported logs are raw data, without any stories, and export a subset of the endpoint data without filtering or configuration options. For more information, see Endpoints Event Forwarding — included/excluded fields by event type.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Requires the Endpoints Event Forwarding add-on.</p></div>
*   GB Event Forwarding

    Covers all other security data measured by daily ingestion volume (in Gigabytes). This includes non-endpoint logs such as firewall traffic, cloud audit logs, network flow logs, identity data, and general Syslogs from servers and devices. The exported logs are raw data, without any stories, and export all the data without filtering or configuration options.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Requires the GB Event Forwarding add-on</p></div>

Use the **Event Forwarding** page to activate Event Forwarding, to retrieve the path and credentials of your external storage destination on GCP. Once this page is activated, Cortex XDR automatically creates the GCP bucket.

{% hint style="info" %}
### Important

Since data is aggregated and compressed, it may take up to two hours until the data is available in the forwarding bucket.
{% endhint %}

### **Upload to a temporary GCP storage bucket**

Before you begin, ensure that you have the view/edit permission for Data Management. Instance Administrators have this permission by default.

1. Under **Settings** → **Configurations** → **Data Management** → **Event Forwarding**, activate one or more of the following:
   * **Enable GB Event Forwarding**
   * **Enable Endpoints Event Forwarding**
2.  **Save** your selection.

    The **Destination** section displays the details of the GCP bucket created by Cortex XDR, where your data is stored for 14 days. The data is compressed and saved as a line-delimited JSON gzip file.
3. Access GCP Cloud Storage using a Service Account.
   1. **Copy** the storage path displayed.
   2.  **Generate and download** the Service Account JSON WEB TOKEN, which contains the access key.

       Save it in a secure location. If you need to regenerate the access token, **Replace and download** a new token. This action invalidates the previous token.

       The token provides access to all your data stored in this bucket. It must be saved in a safe place.

       Use the storage path and access key to manually retrieve your files or use an API for automated retrieval.
   3. Using the storage path and access key, retrieve your files manually or using an API.
      * [Authenticating as a service account](https://cloud.google.com/docs/authentication/production)
      * [Copying files and objects from GCP](https://cloud.google.com/storage/docs/gsutil/commands/cp)
4. (Optional) Use the Pub/Sub subscription to ensure reliable data retrieval without any loss.
   1. **Copy** the Pub/Sub subscription provided.
   2.  Configure your application or system to receive messages from the Pub/Sub subscription.

       Whenever a new file is added to the GCS bucket, a message is sent to the Pub/Sub subscription. The object path of the file in the bucket has the prefix `internal/`.
   3. Process the received message to initiate the download of the corresponding file.

### **Endpoints Event Forwarding - included/excluded fields by event type**

{% hint style="warning" %}
### Prerequisite

Event Forwarding requires **View/Edit** RBAC permissions for **Data Management** (under **Configurations** → **Data Management**), which are the same permissions required for Parsing Rules, Data Model Rules, and Dataset Management.
{% endhint %}

Endpoints Event Forwarding exports raw, high-fidelity security telemetry collected by EDR, including data from endpoints through the XDR Agent and cloud workloads (VMs, containers, or third-party EDRs). The exported logs are raw data, without any stories, and export a subset of the endpoint data without filtering or configuration options.

<details>

<summary>Types of events exported for the endpoints</summary>

The table below lists the types of events exported for the endpoints and the fields that are included and excluded:

| Exported event type                              | Included field                                         | Excluded field                            |
| ------------------------------------------------ | ------------------------------------------------------ | ----------------------------------------- |
| **Network**                                      | action\_socket\_type                                   | is\_boot\_replay                          |
| action\_remote\_ip                               | action\_proxy                                          |                                           |
| action\_remote\_port                             | action\_network\_app\_ids                              |                                           |
| action\_local\_ip                                | action\_network\_rule\_ids                             |                                           |
| action\_local\_port                              | action\_network\_dpi\_fields                           |                                           |
| action\_network\_connection\_id                  | action\_network\_is\_loopback                          |                                           |
| action\_network\_is\_server                      | action\_upload                                         |                                           |
| action\_network\_creation\_time                  | action\_download                                       |                                           |
| action\_total\_upload                            | action\_network\_stats\_seq                            |                                           |
| action\_total\_download                          | action\_network\_is\_ipv6                              |                                           |
| action\_network\_protocol                        |                                                        |                                           |
| action\_network\_stats\_is\_last                 |                                                        |                                           |
| **Process**                                      | uuid / \_id                                            | action\_process\_causality\_id            |
| action\_process\_os\_pid                         | action\_process\_is\_causality\_root                   |                                           |
| action\_process\_instance\_id                    | action\_process\_is\_replay                            |                                           |
| action\_process\_image\_md5                      | action\_process\_yara\_file\_scan\_result              |                                           |
| action\_process\_image\_sha256                   | action\_process\_wf\_verdict                           |                                           |
| action\_process\_image\_path                     | action\_process\_static\_analysis\_score               |                                           |
| action\_process\_image\_name                     | execution\_actor\_causality\_id                        |                                           |
| action\_process\_image\_extension                | action\_process\_ns\_pid                               |                                           |
| action\_process\_image\_command\_line            | action\_process\_container\_id                         |                                           |
| action\_process\_signature\_product              | action\_process\_is\_container\_root                   |                                           |
| action\_process\_signature\_vendor               | action\_process\_image\_command\_line\_indices         |                                           |
| action\_process\_signature\_is\_embedded         | action\_process\_is\_special                           |                                           |
| action\_process\_signature\_status               | action\_process\_ns\_user\_sid                         |                                           |
| action\_process\_integrity\_level                | action\_process\_ns\_user\_real\_sid                   |                                           |
| action\_process\_username                        | action\_process\_file\_size                            |                                           |
| action\_process\_user\_sid                       | action\_process\_file\_create\_time                    |                                           |
| action\_process\_in\_txn                         | action\_process\_file\_mod\_time                       |                                           |
| action\_process\_pe\_load\_info                  | action\_process\_remote\_session\_ip                   |                                           |
| action\_process\_peb                             | action\_process\_file\_info                            |                                           |
| action\_process\_peb32                           | action\_process\_device\_info                          |                                           |
| action\_process\_last\_writer\_actor             | execution\_actor\_instance\_id                         |                                           |
| action\_process\_token                           | action\_process\_user\_real\_sid                       |                                           |
| action\_process\_privileges                      | action\_process\_requested\_parent\_pid                |                                           |
| action\_process\_fds                             | action\_process\_requested\_parent\_iid                |                                           |
| action\_process\_scheduled\_task\_name           |                                                        |                                           |
| action\_process\_termination\_date               |                                                        |                                           |
| action\_process\_instance\_execution\_time       |                                                        |                                           |
| action\_process\_termination\_code               |                                                        |                                           |
| **File**                                         | action\_file\_path                                     | action\_file\_wf\_verdict                 |
| action\_file\_name                               | action\_file\_yara\_file\_scan\_result                 |                                           |
| action\_file\_previous\_file\_path               | action\_file\_dir\_query                               |                                           |
| action\_file\_previous\_file\_name               | action\_file\_previous\_device\_info                   |                                           |
| action\_file\_md5                                | action\_file\_device\_info                             |                                           |
| action\_file\_sha256                             | action\_file\_reparse\_path                            |                                           |
| action\_file\_size                               | action\_file\_reparse\_count                           |                                           |
| action\_file\_attributes                         | action\_file\_dirty\_reason                            |                                           |
| action\_file\_create\_time                       | action\_file\_remote\_ip                               |                                           |
| action\_file\_mod\_time                          | action\_file\_remote\_port                             |                                           |
| action\_file\_access\_time                       | action\_file\_remote\_file\_ip                         |                                           |
| action\_file\_type                               | action\_file\_remote\_file\_host                       |                                           |
| action\_file\_operation\_flags                   | action\_file\_sec\_desc                                |                                           |
| action\_file\_mode                               | action\_file\_previous\_file\_extension                |                                           |
| action\_file\_owner                              | action\_file\_extension                                |                                           |
| action\_file\_owner\_name                        | action\_file\_archive\_list                            |                                           |
| action\_file\_group                              | action\_file\_contents                                 |                                           |
| action\_file\_group\_name                        |                                                        |                                           |
| action\_file\_device\_type                       |                                                        |                                           |
| action\_file\_signature\_product                 |                                                        |                                           |
| action\_file\_signature\_vendor                  |                                                        |                                           |
| action\_file\_signature\_is\_embedded            |                                                        |                                           |
| action\_file\_signature\_status                  |                                                        |                                           |
| action\_file\_pe\_info                           |                                                        |                                           |
| action\_file\_prev\_type                         |                                                        |                                           |
| action\_file\_last\_writer\_actor                |                                                        |                                           |
| action\_file\_is\_anonymous                      |                                                        |                                           |
| **Registry**                                     | action\_registry\_value\_type                          |                                           |
| action\_registry\_key\_name                      |                                                        |                                           |
| action\_registry\_data                           |                                                        |                                           |
| action\_registry\_value\_name                    |                                                        |                                           |
| action\_registry\_old\_key\_name                 |                                                        |                                           |
| action\_registry\_file\_path                     |                                                        |                                           |
| action\_registry\_return\_val                    |                                                        |                                           |
| **Injection**                                    | action\_remote\_process\_thread\_id                    | action\_remote\_process\_causality\_id    |
| action\_remote\_process\_os\_pid                 | action\_remote\_process\_is\_causality\_root           |                                           |
| action\_remote\_process\_instance\_id            | action\_remote\_process\_is\_replay                    |                                           |
| action\_remote\_process\_image\_md5              | action\_remote\_process\_image\_extension              |                                           |
| action\_remote\_process\_image\_sha256           | action\_remote\_process\_image\_command\_line\_indices |                                           |
| action\_remote\_process\_image\_path             | action\_remote\_process\_is\_special                   |                                           |
| action\_remote\_process\_image\_name             | action\_remote\_process\_file\_size                    |                                           |
| action\_remote\_process\_image\_command\_line    | action\_remote\_process\_file\_create\_time            |                                           |
| action\_remote\_process\_signature\_product      | action\_remote\_process\_file\_mod\_time               |                                           |
| action\_remote\_process\_signature\_vendor       | action\_remote\_process\_file\_info                    |                                           |
| action\_remote\_process\_signature\_is\_embedded |                                                        |                                           |
| action\_remote\_process\_signature\_status       |                                                        |                                           |
| action\_remote\_process\_thread\_start\_address  |                                                        |                                           |
| action\_remote\_process\_integrity\_level        |                                                        |                                           |
| action\_remote\_process\_username                |                                                        |                                           |
| action\_remote\_process\_user\_sid               |                                                        |                                           |
| address\_mapping                                 |                                                        |                                           |
| **Load Image**                                   | action\_module\_path                                   | action\_module\_is\_replay                |
| action\_module\_md5                              | action\_module\_yara\_file\_scan\_result               |                                           |
| action\_module\_sha256                           | action\_module\_file\_size                             |                                           |
| action\_module\_base\_address                    | action\_module\_file\_create\_time                     |                                           |
| action\_module\_image\_size                      | action\_module\_file\_mod\_time                        |                                           |
| action\_module\_signature\_product               | action\_module\_file\_access\_time                     |                                           |
| action\_module\_signature\_vendor                | action\_module\_device\_info                           |                                           |
| action\_module\_signature\_is\_embedded          | action\_module\_wf\_verdict                            |                                           |
| action\_module\_signature\_status                |                                                        |                                           |
| action\_module\_file\_info                       |                                                        |                                           |
| action\_module\_last\_writer\_actor              |                                                        |                                           |
| action\_module\_other\_load\_location            |                                                        |                                           |
| action\_module\_page\_protection                 |                                                        |                                           |
| action\_module\_system\_properties               |                                                        |                                           |
| action\_module\_code\_integrity                  |                                                        |                                           |
| action\_module\_boot\_code\_integrity            |                                                        |                                           |
| **User Status Change**                           | action\_user\_status                                   |                                           |
| action\_username                                 |                                                        |                                           |
| action\_user\_status\_sid                        |                                                        |                                           |
| action\_user\_session\_id                        |                                                        |                                           |
| action\_user\_is\_local\_session                 |                                                        |                                           |
| **Host Status Change**                           | action\_boot\_time                                     |                                           |
| action\_powered\_off                             |                                                        |                                           |
| **Agent Status Change**                          |                                                        | action\_boot\_instance\_cleanup\_required |
|                                                  | agent\_status\_component                               |                                           |
| **Host Metadata Discovery/Change**               | host\_metadata\_interface\_map                         |                                           |
| host\_metadata\_hostname                         |                                                        |                                           |
| host\_metadata\_domain                           |                                                        |                                           |

</details>

<details>

<summary>Common fields for all event types</summary>

The table below lists the common fields for all event types and the fields that are included and excluded.

| Common fields for all event types | Included field                        | Excluded field                          |
| --------------------------------- | ------------------------------------- | --------------------------------------- |
| **Agent**                         | agent\_content\_version               | agent\_install\_type                    |
|                                   | agent\_hostname                       | event\_utc\_diff\_minutes               |
|                                   | agent\_interface\_map                 | manifest\_file\_version                 |
|                                   | agent\_os\_sub\_type                  | source\_message\_id                     |
|                                   | agent\_os\_type                       | zip\_id                                 |
|                                   | agent\_version                        | agent\_request\_time                    |
|                                   | agent\_id                             | server\_request\_time                   |
|                                   | agent\_ip\_addresses                  | agent\_id\_hash                         |
|                                   | agent\_ip\_addresses\_v6              | agent\_id\_hash\_bre                    |
|                                   |                                       | backtrace\_identities                   |
|                                   |                                       | \_product                               |
|                                   |                                       | \_vendor                                |
|                                   |                                       | actor\_fields                           |
|                                   |                                       | agent\_is\_vdi                          |
| **Common**                        | event\_version                        | event\_is\_impersonated                 |
|                                   | event\_type                           | event\_is\_replay                       |
|                                   | event\_sub\_type                      | event\_impersonation\_status            |
|                                   | event\_id                             | event\_is\_simulated                    |
|                                   | event\_timestamp                      | event\_user\_presence                   |
|                                   | event\_rpc\_interface\_uuid           | agent\_host\_boot\_time                 |
|                                   | event\_rpc\_func\_opnum               | agent\_session\_start\_time             |
|                                   |                                       | event\_validity\_enum                   |
|                                   |                                       | event\_invalidity\_field                |
|                                   |                                       | event\_rpc\_inteface\_version\_major    |
|                                   |                                       | event\_rpc\_inteface\_version\_minor    |
|                                   |                                       | event\_rpc\_protocol                    |
|                                   |                                       | event\_address\_mapped                  |
|                                   |                                       | event\_user\_presence\_status           |
| **Actor**                         | os\_actor\_local\_ip                  | actor\_ns\_user\_sid                    |
|                                   | os\_actor\_local\_port                | actor\_process\_auth\_id                |
|                                   | os\_actor\_primary\_user\_sid         | actor\_process\_causality\_id           |
|                                   | os\_actor\_primary\_username          | actor\_process\_ns\_pid                 |
|                                   | os\_actor\_process\_command\_line     | actor\_process\_session\_id             |
|                                   | os\_actor\_process\_image\_md5        | actor\_process\_signature\_is\_embedded |
|                                   | os\_actor\_process\_image\_name       | actor\_process\_signature\_product      |
|                                   | os\_actor\_process\_image\_path       | actor\_process\_signature\_vendor       |
|                                   | os\_actor\_process\_image\_sha256     | actor\_remote\_host                     |
|                                   | os\_actor\_process\_signature\_status | actor\_remote\_pipe\_name               |
|                                   | os\_actor\_process\_logon\_id         | actor\_remote\_port                     |
|                                   | os\_actor\_process\_os\_pid           | actor\_rpc\_interface\_version\_major   |
|                                   | os\_actor\_remote\_ip                 | actor\_rpc\_interface\_version\_minor   |
|                                   | os\_actor\_process\_instance\_id      | actor\_rpc\_protocol                    |
|                                   | os\_actor\_thread\_thread\_id         | actor\_type                             |
|                                   |                                       | actor\_rpc\_func\_opnum                 |
|                                   |                                       | actor\_rpc\_interface\_uuid             |
|                                   |                                       | actor\_process\_device\_info            |
|                                   |                                       | actor\_process\_execution\_time         |
|                                   |                                       | actor\_process\_file\_create\_time      |
|                                   |                                       | actor\_process\_file\_mod\_time         |
|                                   |                                       | actor\_process\_file\_size              |
|                                   |                                       | actor\_process\_image\_extension        |
|                                   |                                       | actor\_process\_instance\_id            |
|                                   |                                       | actor\_process\_command\_line\_indices  |
|                                   |                                       | actor\_process\_integrity\_level        |
|                                   |                                       | actor\_process\_is\_special             |
|                                   |                                       | actor\_process\_last\_writer\_actor     |
|                                   |                                       | actor\_process\_instance\_id            |
|                                   |                                       | actor\_thread\_thread\_id               |
|                                   |                                       | actor\_is\_injected\_thread             |
|                                   |                                       | actor\_causality\_id                    |
|                                   |                                       | actor\_effective\_username              |
|                                   |                                       | actor\_effective\_user\_sid             |

</details>
