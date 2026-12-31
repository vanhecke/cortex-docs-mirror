# IBM Cloud Object Storage bucket is not restricted to Private IP ranges
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_CLOUD_OBJECT_STORAGE_BUCKET
Clouds: IBM_CLOUD
FID: 60000890
FType: IBM Cloud Object Storage bucket is not restricted to Private IP ranges
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-object-storage-bucket-is-not-restricted-to-private-ip-ranges

## Description

Object Storage buckets without a firewall restricting access to private IP ranges accept connections from any network location, exposing stored objects to direct retrieval from the public internet. The bucket firewall limits which source addresses may reach the bucket endpoint. With no firewall configured, or with an allowed address outside the private ranges, reachability is governed solely by identity and access controls. A single leaked credential, an over-permissive access policy or a signed URL then becomes sufficient to read or modify objects from anywhere, with no network boundary to contain the attempt. Attackers routinely scan for reachable storage endpoints precisely because network exposure converts a credential problem into a data-loss event. Unrestricted network reach widens the attack surface from the organisation's own networks to the entire internet and removes a layer of defence that operates independently of identity. It also prevents the organisation from demonstrating that regulated data is reachable only from controlled networks, which many frameworks require irrespective of the strength of authentication. Configure the bucket firewall to permit only addresses within the organisation's private ranges or an explicitly approved allowlist, and prefer private endpoints for service-to-service access. Review allowed addresses regularly, remove entries that are no longer needed, and alert on changes that widen the permitted range.

## Remediation

Manual steps: IBM Cloud Object Storage Bucket - Manual remediation steps: To set a list of authorised IP addresses or remove the public IP from the IBM cloud object storage, Log in to the IBM Cloud Console Click on the menu icon and navigate to 'Resource list'. From the list of resources, select the object storage instance in which the reported bucket resides Select the bucket to which you want to limit access to authorised IP addresses Select the 'Firewall (legacy)' dropdown under the 'Permissions' tab Click on 'Edit' and Click on 'Add' and specify a list of IP addresses from the IBM cloud private IP range in CIDR notation, for example. 192.168.0.0/16, fe80:021b::0/64. Addresses can follow either IPv4 or IPv6 standards Click 'Add', or click on the public IP address presented in the IP address tab, and then click 'Delete' Click 'Save All' to enforce the firewall
