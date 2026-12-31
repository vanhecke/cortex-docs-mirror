# GCP Dataproc Serverless Session is using default network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GCLOUD_DATAPROC_SERVERLESS_SESSION
Clouds: GCP
FID: 60001536
FType: GCP Dataproc Serverless Session is using default network
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-dataproc-serverless-session-is-using-default-network

## Description

Dataproc Serverless sessions using the default network in GCP pose a significant security risk. This misconfiguration exposes resources to unintended network access and lacks essential security controls. The default network in GCP provides broad, unrestricted access between all instances. This lack of network segmentation allows unauthorized communication between sensitive and non-sensitive workloads. An attacker exploiting a misconfigured application within one instance could easily pivot to other instances within the default network. This lack of isolation dramatically increases the attack surface and the potential for data breaches or system compromises. The impact of this misconfiguration includes data breaches, unauthorized access to sensitive information, and compromised application integrity. Employing a custom VPC with appropriate firewall rules and network segmentation ensures that only authorized traffic can access resources. This practice enhances security posture and reduces the likelihood of successful attacks. To mitigate this risk, use a custom Virtual Private Cloud (VPC) network for Dataproc Serverless. Configure appropriate firewall rules to restrict inbound and outbound network traffic to only authorized sources and destinations. Implement network segmentation by creating subnets for different workloads, further limiting the impact of potential breaches.

## Remediation

VPC Network cannot be changed for existing Dataproc Serverless Session. A new Dataproc Serverless Session should be created with appropriate network. To create a new Dataproc Serverless Session using Session template, please refer to the steps below: Login to the GCP console Navigate to the 'Dataproc' service In side panel, under 'Serverless', go to 'Interactive Templates' Click on the template name to be used for creating the session Click 'CREATE SESSION' Following gcloud command can be used to create a new Dataproc Serverless Session: gcloud beta dataproc sessions create command <session_name> For more details on the command above, please refer to the link below: https://cloud.google.com/sdk/gcloud/reference/beta/dataproc/sessions/create
