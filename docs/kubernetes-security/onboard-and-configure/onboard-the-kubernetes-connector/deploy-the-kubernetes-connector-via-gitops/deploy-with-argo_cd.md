# Deploy with Argo CD

Path: Kubernetes Security > Onboard and configure > Onboard the Kubernetes Connector > Deploy the Kubernetes Connector via GitOps > Deploy with Argo CD
Source: https://cortex-docs.paloaltonetworks.com/kubernetes-security/onboard-and-configure/onboard-the-kubernetes-connector/deploy-the-kubernetes-connector-via-gitops/deploy-with-argo_cd
Products: cortex-cloud, kspm
Summary: Deploy the Cortex KSPM agent to on-premises Kubernetes clusters using Argo CD.
Deploy the Cortex KSPM agent to on-premises Kubernetes clusters using Argo CD. Argo CD is a declarative GitOps continuous delivery tool that automates agent deployment and configuration synchronization from a Git repository.

1.  Install Argo CD.

    ```bash
    kubectl create namespace argocd
    kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
    ```
2.  Connect Argo CD to a git repository.

    ```bash
    # HTTPS based authentication
    cat <<EOF | kubectl apply -f -
    apiVersion: v1
    kind: Secret
    metadata:
      name: gitlab-repo
      namespace: argocd
      labels:
        argocd.argoproj.io/secret-type: repository
    stringData:
      type: git
      url: https://gitlab.example.com/kspm/kspm-gitops.git
      username: <GIT_USERNAME>
      password: <GIT_TOKEN>
    EOF
    ```
    ```bash
    # SSH based authentication
    cat <<EOF | kubectl apply -f -
    apiVersion: v1
    kind: Secret
    metadata:
      name: gitlab-repo
      namespace: argocd
      labels:
        argocd.argoproj.io/secret-type: repository
    stringData:
      type: git
      url: git@gitlab.example.com:kspm/kspm-gitops.git
      sshPrivateKey: |
        -----BEGIN OPENSSH PRIVATE KEY-----
        <your-private-key>
        -----END OPENSSH PRIVATE KEY-----
    EOF
    ```

3.  Apply the Argo CD Application manifest.

    ```bash
    kubectl apply -f charts/overlays/application.yaml
    ```
