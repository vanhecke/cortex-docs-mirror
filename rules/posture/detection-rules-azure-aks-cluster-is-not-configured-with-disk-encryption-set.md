# Azure AKS cluster is not configured with disk encryption set

ID: posture/detection-rules-azure-aks-cluster-is-not-configured-with-disk-encryption-set
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Kubernetes Service (AKS) clusters lacking disk encryption are susceptible to data breaches if compromised. Unauthorized access could lead to sensitive data exposure, impacting confidentiality and potentially regulatory compliance. The AKS cluster's disk encryption setting controls encryption at rest for the underlying storage. Failure to enable disk encryption leaves cluster data vulnerable to attacks targeting the storage layer. A successful attack could result in data exfiltration or modification, severely impacting business operations and potentially causing financial and reputational damage. An unencrypted AKS cluster significantly increases the risk of data loss or unauthorized access. Maintaining data encryption at rest is crucial for protecting sensitive information and complying with industry regulations. Strong encryption safeguards data even if the underlying infrastructure is compromised. To mitigate this risk, ensure all AKS clusters have disk encryption enabled. Leverage Azure Key Vault to manage encryption keys securely. Regularly audit cluster configurations to verify the encryption setting remains active.

## Response

Log in to the Azure portal Navigate to Kubernetes services dashboard Click on the reported Kubernetes cluster Under Setting section, Click on 'Security configuration' Select 'Enable secret store CSI driver' NOTE: Once the CSI driver is enabled, Azure will deploy additional pods onto the cluster. You'll still need to configure Azure Key Vault, define secrets to securely fetch, and redeploy the application to use these secrets. For more details: https://azure.github.io/secrets-store-csi-driver-provider-azure/docs/demos/standard-walkthrough/ Click on 'Apply'
