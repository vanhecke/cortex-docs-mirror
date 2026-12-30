# AWS EKS control plane logging disabled misconfiguration detected in code

ID: appsec/appsec_aws_37
Severity: Low
Tags: cortex-cloud, appsec

Amazon EKS control plane logging provides valuable diagnostic logs for all control plane related actions. Logging streams include cover for the following modules: Kubernetes API server component logs (api) see kube-apiserver in the Kubernetes documentation. Audit (audit). Kubernetes audit logs provide a record of the individual users, administrators, or system components that have affected your cluster. For more information, see Auditing in the Kubernetes documentation. Authenticator (authenticator). For more information, see authorization in the Kubernetes documentation. Controller manager (controllerManager). For more information, see kube-controller-manager in the Kubernetes documentation. Scheduler (scheduler). For more information, see kube-scheduler in the Kubernetes documentation. Amazon EKS control plane logging is used to detect anomalous configuration activity by your customer. It is used to track configuration changes conducted manually and programmatically, and trace back unapproved changes.

## Response

The code below enables control plane logging. Resource: aws_eks_cluster Attributes: enabled_cluster_log_types resource "aws_eks_cluster" "pike" { name_prefix= var.name role_arn = aws_iam_role.pike vpc_config { endpoint_public_access = false subnet_ids = var.subnet_ids } tags = { pike="permissions" } encryption_config { resources = ["secrets"] } + enabled_cluster_log_types = ["api", "audit", "authenticator","controllerManager","scheduler"] }
