# Discovery Engine
> Learn how Cortex Discovery Engine identifies and discovers cloud assets.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/asset-management/all-cloud-assets/discovery-engine, cortex-xdr/detect-investigate-and-respond-to-threats/asset-management/all-cloud-assets/discovery-engine, cortex-cloud-posture-management/cloud-inventory-and-environment/all-cloud-assets/discovery-engine, cortex-cloud-runtime-security/asset-managment/all-cloud-assets/discovery-engine

[only XSIAM CLOUD-PM]

The Discovery Engine is an essential component of Cortex's security posture management. The Discovery Engine scans your onboarded cloud accounts and discovers your assets, services and resources. The discovered assets are added to the Unified Asset Inventory. Once these assets are identified, they can be scanned for misconfigurations and vulnerabilities, ensuring the security of your cloud environments. For the cloud service provider (CSP) permissions that the Discovery Engine requires, see the following pages: [AWS](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/discovery-engine.md), [Microsoft Azure](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine.md), [GCP](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine.md), [OCI](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/oracle-cloud-infrastructure-oci-provider-permissions/discovery-engine.md), [Alibaba Cloud](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine.md), and [IBM Cloud](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine.md).

[/only]

[only XDR]

**Discovery Engine**

**Note:**
### Notice

This feature is included with a Cloud Runtime Security or Cloud Posture Security add-on.

The Discovery Engine is an essential component of Cortex XDR's security posture management. The Discovery Engine scans your onboarded cloud accounts and discovers your assets, services and resources. The discovered assets are added to the Unified Asset Inventory. Once these assets are identified, they can be scanned for misconfigurations and vulnerabilities, ensuring the security of your cloud environments. The cloud service provider (CSP) permissions that are required for the Discovery Engine are available [here](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions.md).

[/only]

[only CLOUD-RT]

The Discovery Engine is an essential component of Cortex Cloud's security posture management. The Discovery Engine scans your onboarded cloud accounts and discovers your assets, services and resources. The discovered assets are added to the Unified Asset Inventory. Once these assets are identified, they can be scanned for misconfigurations and vulnerabilities, ensuring the security of your cloud environments. The cloud service provider (CSP) permissions that are required for the Discovery Engine are available here.

[/only]

The Discovery Engine performs three main functionalities:

* **Full discovery scans:** The Discovery Engine calls all of the APIs in the discovery catalog (depending on the scope defined in the onboarding wizard) to scan every visible asset, service, and resource in the onboarded CSP. This full scan is performed every 12 hours.
* **Event Assisted Ingestion (EAI):** Using the collection of audit logs (whether enabled as part of the onboarding process or collected separately using a data collector), Cortex analyzes the audit logs and identifies specific events or changes to certain asset types. If a change is identified, it triggers the Discovery Engine to scan that specific resource. This enables near-real-time discovery for specific assets, including VMs and data assets across AWS and GCP.
* **On-demand scans:** You can initiate a discovery scan for a specific CSP account or cloud instance using the **Discover Now** option. This option is available by right-clicking the account and selecting **Discover Now** . For a cloud instance, click the **More options** icon and select **Discovery Now**. Note that you can initiate an on-demand scan as long as there is no scan currently in progress. If a scan is already in progress, wait until it completes before initiating a new scan. A discovery scan can vary in duration based on the number of resources being scanned.

### **How does the Discovery Engine work?**

[only XSIAM CLOUD-PM]

The Discovery Engine is an API collection engine that gathers information about your cloud environment. The engine executes resource ingestion templates (RIT) that define which CSP APIs and actions to call in order to collect, stitch, and normalize data. This process ensures the information is consistent. Once normalized, relevant assets are added or updated in the unified asset inventory. The specific APIs it calls are detailed in the [discovery catalog](../../../readme~k8s.md), organized according to RITs. The processed data collected by the RITs is used to maintain an up-to-date inventory of all your cloud assets in the unified asset inventory.

[/only]

[only XDR CLOUD-RT]

The Discovery Engine is an API collection engine that gathers information about your cloud environment. The engine executes resource ingestion templates (RIT) that define which CSP APIs and actions to call in order to collect, stitch, and normalize data. This process ensures the information is consistent. Once normalized, relevant assets are added or updated in the unified asset inventory. The specific APIs it calls are detailed in the [discovery catalog](../../../readme~k8s.md) , organized according to RITs. The processed data collected by the RITs is used to maintain an up-to-date inventory of all your cloud assets in the unified asset inventory.

[/only]

[only XSIAM XDR CLOUD-PM]

### Discovery optimization and health monitoring

For AWS, Azure, and GCP, the discovery engine includes optimization techniques to improve health monitoring and provide a cleaner troubleshooting experience.

* Blocked service discovery errors: See exactly where your own cloud policies stop Cortex from scanning. When a service is blocked by policy, Cortex raises a Warning log prefixed by \[BLOCKED\_BY\_POLICY] in the side panel Errors tab and reflects it in the overall discovery status. To reduce system and environment load, the engine stops scanning the blocked service by default for 18 hours once the restriction is identified (this can be adjusted per tenant).
* Improved regional discovery results: Spend less time chasing errors that are not real problems. The discovery engine now recognizes when a service is unavailable in a configured region and stops reporting those calls as connector failures. These regional limitations are ignored and are not added to auditing logs.
* Unified health status: To provide a consistent view of cloud health, the organization-level status now directly affects the health status of the Asset Discovery Service (ADS). Organizational discovery status is aggregated into the overall health monitoring view, ensuring that account-level statuses accurately reflect the health of the entire organization.

[/only]

### **Technical details**

[only XSIAM]

* **API limits:** The Discovery Engine has no limit to the number of CSP APIs it calls; the goal is to provide a current and comprehensive view of your entire cloud environment. The number of API calls made by the Discovery Engine depends on the number of resources in your cloud environment, the frequency of changes to EAI-supported assets, and how often you run on-demand scans.
* **Retry mechanism:** The Discovery Engine implements an exponential backoff mechanism with up to three retries, with a maximum of 1.5 minutes for retry attempts.
* **Infrastructure:** The Discovery Engine always performs its functionality from the Cortex XSIAM tenant, regardless of whether you selected Cloud Scan or Scan with Outpost in the onboarding wizard.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

* **API limits:** The Discovery Engine has no limit to the number of CSP APIs it calls; the goal is to provide a current and comprehensive view of your entire cloud environment. The number of API calls made by the Discovery Engine depends on the number of resources in your cloud environment, the frequency of changes to EAI-supported assets, and how often you run on-demand scans.
* **Retry mechanism:** The Discovery Engine implements an exponential backoff mechanism with up to three retries with a maximum of 1.5 minutes for retry attempts.
* **Infrastructure:** The Discovery Engine always performs its functionality from the Cortex tenant, regardless of whether you selected Cloud Scan or Scan with Outpost in the onboarding wizard.

[/only]

### **Discovery catalog**

The [discovery catalog](../../../readme~k8s.md) lists all of the resource ingestion templates (RIT). Each RIT has the following details:

* **RIT NAME:** The name of the template
* **PROVIDER:** The cloud service provider associated with this RIT
* **SERVICE:** The specific API service invoked by the Discovery Engine as part of this RIT
* **ACTION:** The action performed by the API service
* **SCOPE:** Whether the action is performed on a regional scope or a global scope
* **ASSET TYPE:** The asset type created from resources identified by this RIT. If there is no asset type listed, this RIT does not create an asset. It is an intermediary RIT used to support execution of other RITs.
