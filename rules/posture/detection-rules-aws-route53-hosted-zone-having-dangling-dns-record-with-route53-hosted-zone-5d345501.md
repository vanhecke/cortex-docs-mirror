# AWS Route53 Hosted Zone having dangling DNS record with subdomain takeover risk associated with AWS Elastic Beanstalk Instance

ID: posture/detection-rules-aws-route53-hosted-zone-having-dangling-dns-record-with-route53-hosted-zone-5d345501
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Dangling DNS records in AWS Route53 Hosted Zones, pointing to non-existent Elastic Beanstalk instances, create a subdomain takeover risk. Attackers could exploit this misconfiguration to register a similar Elastic Beanstalk instance, gaining control of the subdomain for malicious purposes. Route53 manages DNS records for domains. A CNAME record in a Hosted Zone points a subdomain to another domain. If the target Elastic Beanstalk instance is deleted, the CNAME becomes 'dangling', leaving the subdomain vulnerable. An attacker can create a new Elastic Beanstalk instance with the same name in their own account, redirecting traffic to malicious content. Successful exploitation allows attackers to perform phishing, malware distribution, and other harmful activities under the compromised subdomain, damaging reputation and potentially leading to data breaches. Removing dangling CNAME records ensures that only valid resources are accessible via the DNS. To mitigate this risk, regularly review Route53 Hosted Zones for CNAME records pointing to deleted Elastic Beanstalk instances. Delete these dangling records promptly. Implement automated checks to identify and alert on such misconfigurations. Consider using a process for decommissioning resources to prevent the creation of dangling records in the first place.

## Response

Identify DNS record entry pointing to a non-existing Elastic Beanstalk (EBS) resource. To remove DNS record entry, follow steps given in following URL: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-deleting.html
