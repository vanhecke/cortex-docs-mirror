# Kubernetes Security permissions
> Review the Microsoft Azure Kubernetes Security permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security

Opt-in. Cortex onboarding provisions read-only Kubernetes roles that let Cortex assess the posture of your managed Kubernetes clusters. Access is agentless: Cortex authenticates with a short-lived token at scan time and creates no cloud-side configuration or tags on your clusters, so offboarding removes only the role and leaves nothing behind on your clusters.

The following table lists the roles and policies that Cortex uses for Kubernetes Security:

| Role or policy | Description | Created when |
|---|---|---|
| [KSPMAgentlessK8sReader](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security/kspmagentlessk8sreader.md) | Cortex provisions the `KSPMAgentlessK8sReader` custom role and assigns it to the Cortex principal at the subscription scope, granting read-only Kubernetes API access to your Azure Kubernetes Service (AKS) clusters. | Kubernetes Security capability enabled. |
