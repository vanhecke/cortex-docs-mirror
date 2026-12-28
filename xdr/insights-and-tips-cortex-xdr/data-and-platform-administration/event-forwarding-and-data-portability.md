---
description: >-
  Learn how to export Cortex XDR event data, query results, detection rules,
  playbooks, scripts, and layouts for integration or migration.
tags:
  - cortex-xdr
---

# Event forwarding and data portability

You can export your data and the content you build, for archiving, integration with other tools, or migration.

| What                        | How                                                                                                              | Format                               |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| Ingested and parsed data    | **Event Forwarding** add-on. Data is exported to a temporary Google Cloud Storage bucket, available for 14 days. | Line-delimited JSON, gzip-compressed |
| Query results               | XQL Search export, or the XQL APIs                                                                               | TSV or JSON                          |
| Correlation rules           | Export from the rules table, or with the API                                                                     | JSON (XQL logic)                     |
| Playbooks, scripts, layouts | Export individual items or a custom content bundle                                                               | YAML and JSON                        |
| Agents                      | Uninstall in bulk from the console                                                                               | Not applicable                       |

### Event Forwarding

Enable **GB Event Forwarding** (non-endpoint data, such as firewall, cloud, and identity logs), **Endpoints Event Forwarding** (raw endpoint telemetry), or both. Cortex XDR creates the bucket and gives you the path and service account credentials. Optionally subscribe to the Pub/Sub topic to be notified of new files; messages are available for 7 days. Data can take up to two hours to appear. See [Manage Event Forwarding](https://cortex-docs.paloaltonetworks.com/cortex-xdr-5.x/configure-cortex-xdr/data-management/manage-event-forwarding).

{% hint style="info" %}
Playbooks and detection rules are exported in open formats (YAML, JSON, and XQL text). Another platform needs to translate the logic into its own language.
{% endhint %}
