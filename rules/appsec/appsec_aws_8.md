# AWS EC2 Auto Scaling Launch Configuration is not using encrypted EBS volumes misconfiguration detect

ID: appsec/appsec_aws_8
Severity: Low
Tags: cortex-cloud, appsec

Amazon Elastic Block Store (EBS) volumes allow you to create encrypted launch configurations when creating EC2 instances and auto scaling. When the entire EBS volume is encrypted, data stored at rest on the volume, disk I/O, snapshots created from the volume, and data in-transit between EBS and EC2 are all encrypted.

## Response

Resource: AWS::AutoScaling::LaunchConfiguration Attribute: Properties.BlockDeviceMappings AutoScalingConfig: Type: AWS::AutoScaling::LaunchConfiguration Properties: ... BlockDeviceMappings: - DeviceName: "/dev/sdk" + Ebs: ... + Encrypted: true - DeviceName: "/dev/sdf" Ebs: ... - Encrypted: false - DeviceName: "/dev/sdc" - VirtualName: ephermal
