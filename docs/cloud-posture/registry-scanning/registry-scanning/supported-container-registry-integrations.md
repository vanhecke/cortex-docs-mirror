# Supported container registry integrations

Path: Cortex Cloud Posture Management > Registry scanning > Supported container registry integrations
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/registry-scanning/registry-scanning/supported-container-registry-integrations
Products: cortex-cloud, cortex-cloud-posture
Summary: Learn about supported container registry integrations in Cortex Cloud
Container Registry scanning supports both managed cloud registries and third-party registry integrations, allowing you to monitor container images across various environments.

**Managed Cloud Registries**

The container registry scanner automatically detects and scans container registries and images within your onboarded cloud accounts. Supported registries include:

* Amazon Elastic Container Registry (ECR)
* Azure Container Registry (ACR)
* Google Artifact Registry (GAR)
* Oracle Cloud Infrastructure (OCI) Artifact Registry

For more details, see configure registry scanning for cloud accounts.

**Third-Party Integrations**

The container registry scanner supports agentless scanning of container images by direct integration with various third-party registries, independent of the cloud account onboarding process. These integrations include a streamlined, user-friendly connector configuration experience for the following:

* Docker Hub
* Docker V2 compliant registries
* GitLab Container Registry
* Harbor Registry
* JFrog Container Registry
* Sonatype Nexus Repository Manager

Cortex Cloud also scans images in the Red Hat OpenShift integrated container registry. Because this registry runs inside your cluster, scans are performed in-cluster through the Kubernetes connector. For more details, see OpenShift container registry.
