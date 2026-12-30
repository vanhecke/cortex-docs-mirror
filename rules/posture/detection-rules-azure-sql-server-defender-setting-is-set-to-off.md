# Azure SQL server Defender setting is set to Off

ID: posture/detection-rules-azure-sql-server-defender-setting-is-set-to-off
Severity: Informational
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure SQL servers with the Defender setting disabled are exposed to increased security risks. Disabling Azure SQL Server Defender eliminates crucial security monitoring and threat detection capabilities. Azure SQL Server Defender offers advanced threat protection, detecting anomalous activities, SQL injection attempts, and unusual database access patterns. Without it, attackers can exploit vulnerabilities undetected, leading to data breaches, unauthorized access, and service disruption. This lack of protection significantly increases the attack surface. The impact of this misconfiguration includes compromised data, operational downtime, regulatory non-compliance, and reputational damage. Enabling Azure SQL Server Defender is critical for maintaining a robust security posture and proactively mitigating threats. It provides essential insights into potential attacks, facilitating timely response and minimizing damage. To remediate, immediately enable Azure SQL Server Defender on all affected Azure SQL servers. Regularly review and adjust security settings based on evolving threat landscapes. Ensure that alerts are properly configured and monitored to promptly address any identified threats.

## Response

Log in to the Azure Portal Go to the reported SQL server Select 'SQL servers', Click on the SQL server instance you wanted to modify Click on 'Microsoft Defender for Cloud' under 'Security' Click on 'Enable Microsoft Defender for SQL'
