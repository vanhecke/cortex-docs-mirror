# GCP Dataflow jobs are not private misconfiguration detected in code
RuleID: APPSEC_GCP_94
Sev: HIGH
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: Terraform
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-gcp-94

## Impact

Cloud Dataflow in GCP is a service used for streaming and batch data processing. A Dataflow job consists of at least one management node and one compute node (both are GCE VMs). By default, these nodes are configured with public IPs that allow them to communicate with the public internet, but this also means they increase your potential attack surface by being publicly accessible. We recommend you remove the public IPs for your Dataflow jobs. View the official Google documentation for the currently supported internet access configuration options.

## How to Fix

Resource: google_dataflow_job Field: ip_configuration resource "google_dataflow_job" "big_data_job" { name = "dataflow-job" template_gcs_path = "gs://my-bucket/templates/template_file" temp_gcs_location = "gs://my-bucket/tmp_dir" parameters = { foo = "bar" baz = "qux" } - ip_configuration = "WORKER_IP_PUBLIC" + ip_configuration = "WORKER_IP_PRIVATE" }
