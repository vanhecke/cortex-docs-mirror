# AWS Route53 Hosted Zone having dangling DNS record with subdomain takeover risk associated with AWS S3 Bucket
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ROUTE53_HOSTED_ZONE
Clouds: AWS
FID: 60000800
FType: AWS Route53 Hosted Zone having dangling DNS record with subdomain takeover risk associated with AWS S3 Bucket
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-route53-hosted-zone-having-dangling-dns-record-with-route53-hosted-zone-7a6582fb

## Description

Dangling DNS records in AWS Route53 Hosted Zones, pointing to non-existent S3 buckets, create a subdomain takeover risk. An attacker could register a new S3 bucket with the same name, redirecting traffic and potentially compromising user data. The misconfiguration involves a CNAME record in Route53 that references a deleted or non-existent S3 bucket. This allows attackers to create an S3 bucket with the same name, effectively taking control of the subdomain. This can lead to phishing attacks, malware distribution, and data breaches. Impact includes reputational damage, financial losses, and legal liabilities. Maintaining accurate DNS records prevents attackers from exploiting this vulnerability. Deleting dangling DNS entries ensures only valid resources are accessible. To mitigate this, regularly review Route53 Hosted Zones for CNAME records pointing to S3 buckets. Verify the existence of each referenced bucket. Delete any CNAME records associated with non-existent buckets. Implement automated checks to proactively identify and remove dangling DNS entries.

## Remediation

Identify DNS record entry pointing to a non-existing S3 bucket resource. To remove DNS record entry, follow steps given in following URL: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-deleting.html
