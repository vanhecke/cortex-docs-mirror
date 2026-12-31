# IBM Cloud VPC Flow Logs not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_FLOW_LOG_COLLECTOR; IBM_NETWORKING_VPC
Clouds: IBM_CLOUD
FID: 60000783
FType: IBM Cloud VPC Flow Logs not enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-vpc-flow-logs-not-enabled

## Description

IBM Cloud VPC flow logs record the IP traffic traversing a VPC and deliver it to an Object Storage bucket for retention and analysis. A flow log collector is a separate resource that names the thing it observes through a target reference, which may be an entire VPC or an individual instance. This policy identifies VPCs that have no active flow log collector targeting them. The check compares every VPC against the set of active flow log collector targets and reports the VPCs whose identifier appears in none of them, including VPCs whose only collector exists but is switched off. Without flow logs there is no record of network activity within the VPC, which removes the evidence an investigation depends on. Lateral movement between workloads, connections to command and control infrastructure and bulk data transfers all leave their clearest trace in network telemetry, and none of it is captured. The absence is felt only after an incident, when reconstructing what an intruder reached becomes impossible and the scope of a breach cannot be established or bounded with confidence. As a remediation, create a flow log collector whose target is the VPC itself, directing output to an Object Storage bucket with a retention period that matches the organisation's investigative requirements. Verify that the collector reports an active state, and confirm that log delivery is reaching the bucket.

## Remediation

Manual steps: IBM Networking VPC, IBM Flow Log Collector - Manual remediation steps: To configure a Flow log on a VPC, please follow the below URL. Please make sure to provide target as 'VPC': https://cloud.ibm.com/docs/vpc?topic=vpc-ordering-flow-log-collector&interface=ui
