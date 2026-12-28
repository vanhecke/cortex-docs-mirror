---
description: Use Google Kubernetes Engine data with Cortex XDR.
tags:
  - cortex-xdr
---

# Google Kubernetes Engine

{% hint style="info" %}
**Note**

It's also possible to use a Custom - Filebeat based Collector to ingest logs related to file activity on your endpoints and servers without using the Cortex XDR agent. For more information, see [Elasticsearch Filebeat](../elastic/elasticsearch-filebeat).
{% endhint %}

You can configure collecting Google Kubernetes logs and data using a Custom - Filebeat based Collector (standard data source) or with a content pack integration:

| Google Kubernetes Engine (GKE) vendor                                      | Description                                                                                                                                              |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Custom - Filebeat based Collector overview (standard data source) overview | Forward container logs from Google Kubernetes Engine using Elasticsearch Filebeat to Cortex XDR using the Custom - Filebeat based Collector data source. |
| Link to custom collector (standard data source) instructions               | [Ingest logs from Google Kubernetes Engine](google-kubernetes-engine/ingest-logs-from-google-kubernetes-engine)                                          |
