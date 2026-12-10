---
description: Configure Cortex XSIAM Federated Search connections for external data sources.
tags:
  - cortex-xsiam
---

# Federated Search configuration

{% hint style="info" %}
Federated Search is not enabled by default. To enable it in your tenant, contact your Customer Support Team.
{% endhint %}

Before you run federated searches, you must first create an external dataset to run the query.

To define a new external dataset, go to **Settings → Configurations → Data Management → Dataset management → External Datasets** and click Add External Dataset. To query an external dataset after you add it, go to **Investigation & Response → Search → XQL Search** and run an XQL query against it, such as `dataset = external_<name>`.

1. Prerequisites: Perform preliminary steps on your remote storage, such as creating a policy and attaching it to a role.
2.  Connection setup and dataset definition:

    Configure the connection and trust relationship with the CSP.

    Define the dataset name, description, path within the storage, region, and format.
3. Schema Validation: Initiate the process to access the remote storage, pull sample data, and deduce the schema. You can view the auto-detected schema and if the fields aren't accurate, add or delete fields as needed.
4.  Configuration review and dataset creation: Go over the details and create the dataset.

    For instructions for each storage solution, see:

    * [Amazon S3](federated-search-configuration/add-an-amazon-s3-external-dataset)
    * [Google GCS](federated-search-configuration/add-a-google-gcs-external-dataset)
    * [Azure Blob Storage](federated-search-configuration/add-an-azure-blob-storage-external-dataset)
