# Supported container registry integrations

Path: Cortex Cloud Runtime Security > Registry Scanning > Registry scanning > Supported container registry integrations
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/registry-scanning/registry-scanning/supported-container-registry-integrations
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn about supported container registry integrations in Cortex Cloud
Container Registry scanning supports both managed cloud registries and third-party registry integrations, allowing you to monitor container images across various environments.

**Managed Cloud Registries**

The container registry scanner automatically detects and scans container registries and images within your onboarded cloud accounts. Supported registries include:

* Amazon Elastic Container Registry (ECR)
* Azure Container Registry (ACR)
* Google Artifact Registry (GAR)
* Oracle Cloud Infrastructure (OCI) Artifact Registry

For more details, see [configure registry scanning for cloud accounts](../configure-registry-scanning-for-cloud-accounts.md).

**Third-Party Integrations**

The container registry scanner supports agentless scanning of container images by direct integration with various third-party registries, independent of the cloud account onboarding process. These integrations include a streamlined, user-friendly connector configuration experience for the following:

* [Docker Hub](../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker/connect-docker-hub-registry.md)
* [Docker V2 compliant registries](../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker/connect-docker-v2-compliant-container-registry.md)
* [GitLab Container Registry](../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/gitlab/connect-gitlab-container-registry.md)
* [Harbor Registry](../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/harbor/connect-harbor-registry.md)
* [JFrog Container Registry](../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/jfrog/connect-jfrog-container-registry.md)
* [Sonatype Nexus Repository Manager](../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/sonatype-nexus-registry/connect-sonatype-nexus-registry.md)

Cortex Cloud also scans images in the Red Hat OpenShift integrated container registry. Because this registry runs inside your cluster, scans are performed in-cluster through the Kubernetes connector. For more details, see OpenShift container registry.
