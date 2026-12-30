# Azure Storage account container storing activity logs is publicly accessible

ID: posture/detection-rules-azure-storage-account-container-storing-activity-logs-is-publicly-accessible
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Publicly accessible Azure Storage account containers storing activity logs pose a significant security risk. Unauthorized access to these logs could expose sensitive information about account configurations and usage patterns, potentially revealing exploitable weaknesses. Azure Storage accounts offer granular control over access through shared access signatures and access control lists. However, misconfiguration allowing public access to activity log containers bypasses these security mechanisms. Attackers could leverage this to gain insights into the environment, potentially leading to further compromise. The impact of this misconfiguration is the exposure of sensitive operational data, including details about resource configurations, access attempts, and security events. This could aid attackers in identifying and exploiting vulnerabilities within the Azure environment, resulting in data breaches or unauthorized access. Following best practices ensures that only authorized entities can access these sensitive logs. To mitigate this risk, ensure that activity log storage containers have restrictive access policies. Implement least privilege, granting only necessary permissions such as 'read' to authorized users or applications. Regularly review and audit access control lists to identify and revoke unnecessary permissions. Utilize private endpoints to further restrict access and prevent exposure to untrusted IPs.

## Response

Log in to the Azure portal Navigate to 'Storage accounts' Select the reported storage account Under 'Data storage' section, Select 'Containers' Select the container named as 'insight-operational-logs' Click on 'Change access level' Set 'Public access level' to 'Private (no anonymous access)' Click on 'OK'
