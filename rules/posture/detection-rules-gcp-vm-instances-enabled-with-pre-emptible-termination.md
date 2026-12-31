# GCP VM Instances enabled with Pre-Emptible termination
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60000077
FType: GCP VM Instances enabled with Pre-Emptible termination
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instances-enabled-with-pre-emptible-termination

## Description

Pre-emptible Google Compute Engine (GCE) Virtual Machine instances, when enabled with 'Pre-Emptible termination' set to True, risk unexpected service disruptions. These instances can be terminated by Google Cloud Platform (GCP) with little to no notice, primarily to address high demand for resources. GCE's pre-emptible instances offer cost savings by leveraging otherwise unused compute capacity. However, the inherent short-lived nature of these instances presents a significant risk. Applications or services deployed on pre-emptible instances could face unexpected downtime, leading to service outages, data loss, and potential business disruptions. Untrusted IPs accessing these instances further amplify the risk. The impact of this misconfiguration includes application unavailability, data corruption, and compromised business operations. Maintaining reliable service is paramount; therefore, deploying critical applications or sensitive data on pre-emptible instances should be avoided. Prioritizing high-availability and fault-tolerance is crucial for ensuring business continuity. To mitigate this risk, carefully evaluate the suitability of pre-emptible instances for each workload. Use them only for non-critical applications or tasks that can tolerate interruptions. Implement robust autoscaling and failover mechanisms. Regularly monitor the status of pre-emptible instances and plan for potential terminations to minimize disruptions.

## Remediation

Manual steps: Google Compute Engine VM Instance - Manual remediation steps: Once a VM instance is started with Pre-Emptible set to Yes, it cannot be changed. If this instance with Pre-Emptible set is a critical resource, then spin up a new VM instance with necessary services, processes, and updates so that there will be no interruption of services.
