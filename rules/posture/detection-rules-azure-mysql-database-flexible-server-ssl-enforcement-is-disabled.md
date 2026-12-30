# Azure MySQL database flexible server SSL enforcement is disabled

ID: posture/detection-rules-azure-mysql-database-flexible-server-ssl-enforcement-is-disabled
Severity: High
Type: Detection
MITRE: T1600 (T1600) (T1600)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure MySQL flexible servers with SSL enforcement disabled pose a significant security risk. Disabling SSL allows attackers to intercept sensitive data transmitted between applications and the database server. Azure MySQL flexible servers offer SSL enforcement as a security setting. Disabling this setting removes encryption, exposing data in transit to eavesdropping and man-in-the-middle attacks. Untrusted IPs can easily capture credentials and data without SSL encryption. The impact of this misconfiguration is the exposure of sensitive database information, potentially leading to data breaches, unauthorized access, and compliance violations. Enforcing SSL is critical for data confidentiality and integrity, protecting against various attack vectors. To mitigate this risk, ensure SSL enforcement is enabled on all Azure MySQL flexible servers. Regularly review and audit server configurations to detect and remediate any instances where SSL enforcement is disabled. Implement strong network security practices, such as restricting access to trusted IPs only.

## Response

Manual steps: Azure MySQL Flexible Server - Manual remediation steps: To enable MySQL database flexible server SSL connection, refer below URL: https://docs.microsoft.com/en-us/azure/mysql/flexible-server/how-to-connect-tls-ssl
