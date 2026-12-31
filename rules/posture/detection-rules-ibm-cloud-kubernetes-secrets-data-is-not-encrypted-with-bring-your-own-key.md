# IBM Cloud Kubernetes secrets data is not encrypted with bring your own key
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_KUBERNETES_CLUSTER
Clouds: IBM_CLOUD
FID: 60000754
FType: IBM Cloud Kubernetes secrets data is not encrypted with bring your own key
GenFinding: yes
Tactic: TA0006 (TA0006); TA0009 (TA0009)
Tech: T1552 (T1552); T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-kubernetes-secrets-data-is-not-encrypted-with-bring-your-own-key

## Description

Kubernetes cluster secrets stored without a customer-managed key rely on provider-managed default encryption, leaving control over the key that protects sensitive secret data outside the customer's authority. Kubernetes clusters persist secrets such as credentials, tokens, and certificates in the underlying key-value store, and enabling bring-your-own-key encryption wraps that data with a customer-controlled root key managed in a dedicated key management service. When keyProtectEnabled is false on a running cluster, secrets are protected only by default encryption, so the customer cannot rotate, revoke, or audit the key material independently. An adversary who gains access to the cluster data store, backups, or the provider layer can read secret contents without needing a customer-held key, accelerating credential theft and further compromise. Absence of customer-managed key encryption weakens separation of duties and reduces the ability to contain a breach by revoking access to protected data. Secret exposure can cascade into unauthorized access across the applications and services those secrets authenticate, and it undermines compliance requirements that mandate customer control over encryption keys. Enforcing bring-your-own-key ensures that access to secret data can be centrally governed and immediately cut off when a key is disabled. Enable bring-your-own-key encryption on all Kubernetes clusters so that keyProtectEnabled is true, backing cluster secrets with a customer-managed root key stored in a key management service. Configure key rotation policies, restrict key administration through least-privilege access, and monitor key usage to maintain continuous control over the encryption of secret data.

## Remediation

Manual steps: IBM Kubernetes Cluster - Manual remediation steps: Log in to your IBM Cloud console. To view the list of services that are available on IBM Cloud, click 'Catalog'. From the 'All Categories' navigation pane, click the 'Security' category. From the list of services, click the Key Protect tile. Select a service plan, and click Create to provision an instance of Key Protect in the account, region, and resource group where you are logged in. To view a list of your resources, go to 'Menu > Resource List'. From your IBM Cloud resource list, select your provisioned instance of Key Protect. To create a new key, click 'Add +' and select the 'Create a key' window. Specify the key's name and key type. When you are finished filling out the key's details, click 'Add key' to confirm. From the Clusters console, select the cluster that you want to enable encryption for. On the 'Overview' tab, under the 'Cluster details' section, click on 'Enable' at the 'Cluster encryption' field. In the 'Enable cluster encryption' panel, under 'Select the root key by', select 'Instance'. Select the 'Key management service instance' and 'Root key' that you want to use for the encryption. Click 'Enable'. Verify that the KMS enablement process is finished. You can check the progress in the 'Master status' section on the 'Overview' tab. After the KMS provider is enabled in the cluster, data and new secrets that are created in the cluster are automatically encrypted by using your root key.
