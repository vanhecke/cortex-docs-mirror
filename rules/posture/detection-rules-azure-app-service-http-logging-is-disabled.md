# Azure App service HTTP logging is disabled

ID: posture/detection-rules-azure-app-service-http-logging-is-disabled
Severity: Informational
Type: Detection
MITRE: T1685.002 (T1685.002) (T1685.002)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure App Services with disabled HTTP logging pose a significant security risk, hindering threat detection and incident response. This misconfiguration leaves applications vulnerable to attacks that may go unnoticed without log data for analysis. Azure App Services rely on HTTP logging to record incoming requests and responses. Disabling this critical setting prevents the collection of valuable security information, such as suspicious user activity or attempts at unauthorized access. Without logs, attackers can potentially exploit vulnerabilities or compromise the application undetected. The impact of this misconfiguration is severely reduced visibility into application activity, increasing the likelihood of successful attacks and data breaches. Enabling HTTP logging provides essential audit trails for security monitoring, troubleshooting, and regulatory compliance. It also enables timely identification and response to security incidents. To mitigate this risk, enable HTTP logging on all Azure App Services. Configure log retention policies to retain logs for a sufficient period, allowing for thorough analysis of past events. Regularly review these logs for suspicious patterns or anomalous behavior.

## Response

Manual steps: Azure App Service - Manual remediation steps: Configuring http logging via User Interface varies depending on the type of Azure App Service. Alternatively, you may use the CLI command below to configure http logging for all kinds of Azure App Service: az webapp log config --name <App name> --resource-group <Resource Group Name> --web-server-logging filesystem
