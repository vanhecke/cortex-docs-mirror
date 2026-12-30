# Alibaba Cloud OSS bucket accessible to public

ID: posture/detection-rules-alibaba-cloud-oss-bucket-accessible-to-public
Severity: High
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Publicly accessible Alibaba Cloud Object Storage Service (OSS) buckets pose a significant data leakage risk. These buckets, intended for content hosting, may inadvertently expose sensitive enterprise data if not properly configured. Alibaba Cloud OSS offers granular control over bucket access. However, misconfiguration, such as failing to restrict access to authorized users or IP addresses, allows unauthorized access to stored data. This opens the door to data breaches, intellectual property theft, and reputational damage. Attackers can exploit this misconfiguration to exfiltrate sensitive information. The impact of this misconfiguration is the potential exposure of sensitive data, leading to regulatory fines, loss of customer trust, and significant financial losses. Restricting access to only authorized entities ensures data confidentiality and integrity. Implementing robust access controls is crucial for maintaining a secure cloud environment. To mitigate this risk, enforce strict access control lists (ACLs) on all OSS buckets. Regularly audit bucket permissions, ensuring only necessary users and IP addresses have access. Consider utilizing more restrictive access methods like private network access for sensitive data. Implement robust monitoring and alerting for unauthorized access attempts.

## Response

Manual steps: Alibaba OSS Bucket Info - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Object Storage Service In the left-side navigation pane, click on the reported bucket In the 'Basic Settings' tab, In the 'Access Control List (ACL)' Section, Click on 'Configure' For 'Bucket ACL' field, Choose 'Private' option Click on 'Save'
