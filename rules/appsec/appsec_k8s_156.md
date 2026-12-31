# Kubernetes ClusterRoles that grant permissions to approve CertificateSigningRequests are not minimiz
RuleID: APPSEC_K8S_156
Sev: HIGH
Cat: Kubernetes
Subcat: Access Control
FW: Helm, Kubernetes, Kustomize
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-k8s-156

## Impact

ClusterRoles that grant permissions to approve CertificateSigningRequests should be minimized to reduce powerful identities in the cluster. Approving CertificateSigningRequests allows one to issue new credentials for any user or group. As such, ClusterRoles that grant permissions to approve CertificateSigningRequests are granting cluster admin privileges. Minimize such ClusterRoles to limit the number of powerful credentials that if compromised could take over the entire cluster.

## How to Fix

Kind: ClusterRole Arguments: rules ClusterRoles that grant the "update" verbs over the "certificatesigningrequests/approval" and the "approve" verb over "signers" in the "certificates.k8s.io" API group are granting permissions to approve CertificateSigningRequests kind: ClusterRole apiVersion: rbac.authorization.k8s.io/v1 metadata: name: <ClusterRole-name> rules: - apiGroups: ["certificates.k8s.io"] resources: ["certificatesigningrequests"] verbs: ["get", "list", "create] x- apiGroups: ["certificates.k8s.io"] x resources: ["certificatesigningrequests/approval"] x verbs: ["update"] x- apiGroups: ["certificates.k8s.io"] x resources: ["signers"] x verbs: ["approve"]
