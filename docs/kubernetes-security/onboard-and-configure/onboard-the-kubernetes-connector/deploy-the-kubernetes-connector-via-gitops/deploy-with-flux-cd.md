# Deploy with Flux CD

Path: Kubernetes Security > Onboard and configure > Onboard the Kubernetes Connector > Deploy the Kubernetes Connector via GitOps > Deploy with Flux CD
Source: https://cortex-docs.paloaltonetworks.com/kubernetes-security/onboard-and-configure/onboard-the-kubernetes-connector/deploy-the-kubernetes-connector-via-gitops/deploy-with-flux-cd
Products: cortex-cloud, kspm
Summary: Deploy the Cortex KSPM agent to on-premises Kubernetes clusters using Flux CD.
Deploy the Cortex KSPM agent to on-premises Kubernetes clusters using Flux CD. Flux CD is a declarative GitOps continuous delivery tool that automates agent deployment and configuration synchronization from a Git repository.

1.  Install the following Flux controllers:

    * `source-controller`
    * `kustomize-controller`
    * `helm-controller`
    * `notification-controller`

    ```bash
    flux install
    ```
2.  Verify that all controllers are running.

    ```bash
    flux check
    ```
    ```
    #Expected output:
    ✔ helm-controller: deployment ready
    ✔ kustomize-controller: deployment ready
    ✔ notification-controller: deployment ready
    ✔ source-controller: deployment ready
    ```

3.  Create the authentication secret.

    ```bash
    # For username/password or token (HTTP)
    kubectl create secret generic gitlab-auth \
      --namespace=flux-system \
      --from-literal=username=\<GIT\_USERNAME> \
      --from-literal=password=\<GIT\_PASSWORD\_OR\_TOKEN>

    #For SSH-based authentication
    flux create secret git gitlab-auth \
      --namespace=flux-system \
      --url=ssh://git@gitlab.example.com/kspm/kspm-gitops.git \
      --private-key-file=
    ```
4.  Create a GitRepository source.

    ```bash
    flux create source git kspm-gitops \
      --url=https://gitlab.example.com/kspm/kspm-gitops.git \
      --branch=main \
      --interval=1m \
      --secret-ref=gitlab-auth \
      --namespace=flux-system
    ```
5.  Verify the source is connected.

    ```bash
    flux get source git kspm-gitops
    ```
    ```
    #Expected output:
    NAME         REVISION          SUSPENDED  READY  MESSAGE
    kspm-gitops  main@sha1:abc123  False      True   stored artifact for revision 'main@sha1:abc123'
    ```

6.  Deploy the connector.

    ```bash
    flux create kustomization kspm-agent \
      --source=GitRepository/kspm-gitops \
      --path="./charts/overlays" \
      --prune=true \
      --interval=5m
    ```
