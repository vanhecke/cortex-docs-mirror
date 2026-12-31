# EC2 EBS is not optimized misconfiguration detected in code
RuleID: APPSEC_AWS_135
Sev: LOW
Cat: Storage
Subcat: Redundancy
FW: Ansible, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-135

## Impact

Ensuring that EC2 instances are EBS-optimized will help to deliver enhanced performance for EBS workloads. They provide dedicated throughput to Amazon Elastic Block Store (EBS) volumes, which can result in improved EBS performance. Additionally, EBS-optimized instances use a separate network connection for EBS traffic, which can reduce network latency and improve the performance of EBS-intensive workloads.

## How to Fix

In this example, ebs_optimized is set to true that helps improve performance and latency. name: Example amazon.aws.ec2_instance: name: my_ec2_instance image_id: ami-123456 instance_type: t2.micro + ebs_optimized: true
