# AutomationRole

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > Automations permissions > AutomationRole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/automations/automationrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/automations/automationrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/automations/automationrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/automations/automationrole
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/automations/automationrole
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests for the AutomationRole role in the Automations capability.

The following table lists the permissions in the `AutomationRole` role and their purposes:

| Permission | Purpose |
| --- | --- |
| bigquery.datasets.get | Retrieve BigQuery dataset metadata. Cortex XSIAM uses this permission to access dataset configurations, such as access controls and encryption settings, for data security assessment. |
| bigquery.datasets.getIamPolicy | Retrieve IAM policies for BigQuery datasets. Cortex XSIAM uses this permission to analyze access controls and permissions for data security posture management. |
| bigquery.datasets.setIamPolicy | Set IAM policies on BigQuery datasets. Cortex XSIAM uses this permission for remediation automation to modify dataset access controls and fix security policy violations. |
| bigquery.datasets.update | Update BigQuery dataset configurations. Cortex XSIAM uses this permission for remediation automation to modify dataset settings and fix security misconfigurations. |
| cloudasset.assets.searchAllResources | Search and retrieves metadata for all Google Cloud resources (VMs, buckets, networks, and so on) within a specified scope. Cortex XSIAM uses this permission to discover and inventory cloud assets across the GCP environment for automation workflows and security posture assessment. |
| compute.firewalls.create | Create firewall rules in Compute Engine. Cortex XSIAM uses this permission to implement automated remediation actions, such as blocking malicious traffic or isolating compromised resources during incident response. |
| compute.firewalls.get | Retrieve firewall rule configurations. Cortex XSIAM uses this permission to inspect existing firewall rules when evaluating security posture or preparing automated remediation actions. |
| compute.firewalls.list | List all firewall rules in a project. Cortex XSIAM uses this permission to enumerate firewall configurations for security analysis and to identify rules that may need modification during automation workflows. |
| compute.firewalls.update | Modify existing firewall rules. Cortex XSIAM uses this permission to update firewall configurations as part of automated remediation, such as tightening rules or blocking specific IP ranges. |
| compute.images.get | Retrieves Compute Engine image metadata. Cortex XSIAM uses this permission to analyze VM configurations and prepare automation actions involving instance management. |
| compute.instanceGroups.get | Retrieve instance group configurations. Cortex XSIAM uses this permission to understand instance group membership and settings when performing automation actions. |
| compute.instances.get | Retrieve VM instance details. Cortex XSIAM uses this permission to obtain instance configurations, status, and metadata for security analysis and to prepare targeted automation actions. |
| compute.instances.list | List all VM instances in a project. Cortex XSIAM uses this permission to enumerate compute resources for asset inventory, security posture assessment, and to identify instances requiring automated remediation. |
| compute.instances.setLabels | Set labels on VM instances. Cortex XSIAM uses this permission to tag instances during automation workflows, such as marking compromised instances or tracking remediation status. |
| compute.instances.setMetadata | Modify instance metadata. Cortex XSIAM uses this permission to update instance metadata as part of automation actions, such as configuring security-related settings or applying remediation configurations. |
| compute.instances.setServiceAccount | Change the service account attached to an instance. Cortex XSIAM uses this permission for automated remediation to reduce privileges or isolate a compromised workload. |
| compute.instances.setTags | Set network tags on VM instances. Cortex XSIAM uses this permission to modify instance network tags during automation, enabling or restricting firewall rule application as part of security remediation. |
| compute.instances.start | Start stopped VM instances. Cortex XSIAM uses this permission to restart instances as part of automated recovery workflows after remediation actions have been completed. |
| compute.instances.stop | Stop running VM instances. Cortex XSIAM uses this permission to halt compromised or vulnerable instances as an immediate containment action during automated incident response. |
| compute.networks.create | Create VPC networks. Cortex XSIAM uses this permission for automation scenarios that require network isolation, such as creating quarantine networks for compromised resources. |
| compute.networks.get | Retrieve VPC network configurations. Cortex XSIAM uses this permission to analyze network topology and settings when evaluating security posture or preparing network-related automation actions. |
| compute.networks.list | List all VPC networks in a project. Cortex XSIAM uses this permission to enumerate network resources for security analysis and to identify networks that may be affected by automation workflows. |
| compute.networks.updatePolicy | Update network policies. Cortex XSIAM uses this permission to modify network-level security policies as part of automated remediation, such as enabling or configuring network security features. |
| compute.regions.get | Retrieve region information. Cortex XSIAM uses this permission to obtain regional configuration details when performing automation actions that are region-specific. |
| compute.snapshots.get | Retrieves snapshot metadata. Cortex XSIAM uses this permission to inspect existing snapshots when analyzing backup configurations or preparing automation actions related to disk management. |
| compute.snapshots.list | List all snapshots in a project. Cortex XSIAM uses this permission to enumerate snapshots for security analysis and to identify snapshot resources during automation workflows. |
| compute.subnetworks.get | Retrieve subnetwork configurations. Cortex XSIAM uses this permission to analyze subnet settings and IP ranges when evaluating network security or preparing subnet-related automation actions. |
| compute.subnetworks.list | List all subnetworks in a project. Cortex XSIAM uses this permission to enumerate subnet resources for network topology analysis and security posture assessment. |
| compute.subnetworks.setPrivateIpGoogleAccess | Enable or disables Private Google Access on subnets. Cortex XSIAM uses this permission for automated remediation to control whether VMs without external IPs can access Google APIs and services. |
| compute.subnetworks.update | Modify subnetwork configurations. Cortex XSIAM uses this permission to update subnet settings as part of automated remediation, such as modifying IP ranges or enabling security features. |
| compute.zones.get | Retrieve zone information. Cortex XSIAM uses this permission to obtain zone-specific details when performing automation actions that require zone context. |
| container.clusters.get | Retrieve GKE cluster configurations. Cortex XSIAM uses this permission to analyze Kubernetes cluster settings for security posture assessment and to prepare cluster-related automation actions. |
| container.clusters.list | List all GKE clusters in a project. Cortex XSIAM uses this permission to enumerate Kubernetes clusters for asset inventory and to identify clusters that may require security remediation. |
| container.clusters.update | Modify GKE cluster configurations. Cortex XSIAM uses this permission for automated remediation of Kubernetes clusters, such as updating security settings or enabling security features. |
| resourcemanager.projects.getIamPolicy | Retrieve project-level IAM policies. Cortex XSIAM uses this permission to analyze IAM configurations for security assessment and to understand current access controls before performing IAM-related automation. |
| resourcemanager.projects.setIamPolicy | Modify project-level IAM policies. Cortex XSIAM uses this permission for automated IAM remediation, such as removing excessive permissions or revoking access for compromised accounts. |
| storage.buckets.get | Retrieve Cloud Storage bucket metadata. Cortex XSIAM uses this permission to analyze bucket configurations for security assessment, including checking encryption settings and access controls. |
| storage.buckets.getIamPolicy | Retrieve bucket-level IAM policies. Cortex XSIAM uses this permission to analyze bucket access controls for security posture assessment and to identify overly permissive configurations. |
| storage.buckets.getIpFilter | Retrieve bucket IP filtering configurations. Cortex XSIAM uses this permission to analyze network-level access restrictions on buckets for security assessment. |
| storage.buckets.list | List all Cloud Storage buckets in a project. Cortex XSIAM uses this permission to enumerate storage resources for asset inventory and security posture assessment. |
| storage.buckets.setIamPolicy | Modify bucket-level IAM policies. Cortex XSIAM uses this permission for automated remediation of bucket access controls, such as removing public access or restricting permissions. |
| storage.buckets.update | Modify bucket configurations. Cortex XSIAM uses this permission for automated remediation of bucket settings, such as enabling encryption or configuring retention policies. |
| storage.objects.getIamPolicy | Retrieve object-level IAM policies. Cortex XSIAM uses this permission to analyze fine-grained access controls on individual objects for security assessment. |
| storage.objects.list | List objects within Cloud Storage buckets. Cortex XSIAM uses this permission to enumerate bucket contents for security analysis and to identify objects that may require access control remediation. |
