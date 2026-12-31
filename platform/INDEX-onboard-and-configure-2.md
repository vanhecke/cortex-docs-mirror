# Onboard and configure

Up: INDEX.md

- Onboard the Kubernetes Connector | onboard-and-configure/onboard-the-kubernetes-connector.md | K8S | Deploy and configure the Kubernetes Connector using the onboarding wizard.
  - Set a custom cluster name | onboard-and-configure/onboard-the-kubernetes-connector/set-a-custom-cluster-name.md | K8S | Set a readable name for an on-premises Kubernetes cluster before registering the connector.
  - Deploy the Kubernetes Connector via GitOps | onboard-and-configure/onboard-the-kubernetes-connector/deploy-the-kubernetes-connector-via-gitops.md | K8S | Use GitOps to deploy and manage the Kubernetes Connector across multiple clusters with Argo CD or Flux CD.
    - Repository architecture and tenant management | onboard-and-configure/onboard-the-kubernetes-connector/deploy-the-kubernetes-connector-via-gitops/repository-architecture-and-tenant-management.md | K8S | Set up self-contained tenant directories and deployment overlays for Flux or Argo CD GitOps.
    - Deploy with Flux CD | onboard-and-configure/onboard-the-kubernetes-connector/deploy-the-kubernetes-connector-via-gitops/deploy-with-flux-cd.md | K8S | Deploy the Cortex KSPM agent to on-premises Kubernetes clusters using Flux CD.
    - Deploy with Argo CD | onboard-and-configure/onboard-the-kubernetes-connector/deploy-the-kubernetes-connector-via-gitops/deploy-with-argo_cd.md | K8S | Deploy the Cortex KSPM agent to on-premises Kubernetes clusters using Argo CD.
- Mirror connector images to a private registry | onboard-and-configure/mirror-connector-images-to-a-private-registry.md | K8S | Mirror Cortex Cloud Connector images to a private registry for air-gapped Kubernetes deployments.
  - Use kcli to mirror connector images | onboard-and-configure/mirror-connector-images-to-a-private-registry/use-kcli-to-mirror-connector-images.md | K8S | Mirror connector images to a private registry with kcli.
  - Use the OpenShift container registry | onboard-and-configure/mirror-connector-images-to-a-private-registry/openshift-container-registry.md | K8S
- Configure Kubernetes Connector resource limits | onboard-and-configure/configure-kubernetes-connector-resource-limits.md | K8S
- Schedule Kubernetes Connector workloads on tainted nodes | onboard-and-configure/schedule-kubernetes-connector-workloads-on-tainted-nodes.md | K8S | Configure Kubernetes Connector tolerations to control workloads on tainted nodes.
- Agentless Kubernetes security | onboard-and-configure/agentless-kubernetes-security.md | K8S | Monitor Kubernetes inventory and compliance without deploying components in your clusters.
  - Agentless coverage for private clusters | onboard-and-configure/agentless-kubernetes-security/agentless-coverage-for-private-clusters.md | K8S | Scan worker-node disks to secure private EKS and AKS clusters without API access.
