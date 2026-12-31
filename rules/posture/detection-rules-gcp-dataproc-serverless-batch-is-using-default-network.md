# GCP Dataproc Serverless Batch is using default network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GCLOUD_DATAPROC_SERVERLESS_BATCH
Clouds: GCP
FID: 60001535
FType: GCP Dataproc Serverless Batch is using default network
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-dataproc-serverless-batch-is-using-default-network

## Description

GCP Dataproc Serverless Batch instances are deployed on the default network, exposing them to unnecessary risks. This misconfiguration increases the attack surface and compromises security posture. The default network lacks granular control over network traffic and resource isolation. It offers broad access between resources, allowing unauthorized communication between Dataproc instances and other GCP services or external entities. This can lead to data breaches, unauthorized access to sensitive data, and lateral movement within the GCP environment. This misconfiguration significantly impacts the organization's security and compliance posture. A compromised Dataproc Serverless Batch instance could lead to data loss, service disruption, and reputational damage. Implementing a custom Virtual Private Cloud (VPC) network with appropriate firewall rules and subnets is crucial for enhancing security and mitigating risks. To remediate this, use a custom VPC network for Dataproc Serverless Batch. Configure appropriate firewall rules to restrict inbound and outbound traffic to only necessary services and IP addresses. Segment your network using subnets to isolate resources and enhance security. Utilize private Google Access for secure communication with Google services.

## Remediation

VPC Network cannot be changed for existing Dataproc Serverless Batch. A new Serverless Batch should be created with appropriate network. To create a new Dataproc Serverless Batch, please refer to the steps below: Login to the GCP console Navigate to the 'Dataproc' service In side panel, under 'Serverless', go to 'Batches' Click 'CREATE' Under 'Network Configuration' section, select 'Networks in this project' radio button Select appropriate 'Primary network' and 'Subnetwork' from drop down (avoid using 'default' network) Configure rest of the Batch details as required Click 'SUBMIT' To create a new Dataproc Serverless Batch using template, please refer to the steps below: Login to the GCP console Navigate to the 'Dataproc' service In side panel, under 'Serverless', go to 'Batches' Click 'CREATE FROM TEMPLATE' Under 'Network Configuration' section, select 'Networks in this project' radio button Select appropriate 'Primary network' and 'Subnetwork' from drop down (avoid using 'default' network) Configure rest of the Batch details as required Click 'SUBMIT'
