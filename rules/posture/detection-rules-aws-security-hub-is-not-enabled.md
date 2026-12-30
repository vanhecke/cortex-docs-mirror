# AWS Security Hub is not enabled

ID: posture/detection-rules-aws-security-hub-is-not-enabled
Severity: Informational
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Security Hub in specific regions, crucial for aggregating findings and automating security checks, is not enabled, leading to significant gaps in threat detection and security posture monitoring. AWS Security Hub is a centralized security management service consolidates findings from integrated security services and automates compliance checks. When not activated across all operational environments, it creates blind spots, preventing a unified view of the overall security posture. This misconfiguration can obscure critical alerts, delaying incident detection and response, thereby increasing the window of opportunity for an adversary to exploit weaknesses. The direct impact of this misconfiguration includes heightened risk of undetected data exfiltration, regulatory non-compliance, and potential financial and reputational damage. Enabling this service is a best practice as it centralizes security findings, offers continuous monitoring, and provides actionable insights, facilitating proactive security posture management and timely threat response. To mitigate this misconfiguration, enable AWS Security Hub in all regions for consistent visibility and enhanced threat detection across your AWS environment. Verify its configuration to properly aggregate security findings from all integrated services, providing comprehensive coverage. Regularly monitor its centralized dashboard for actionable insights and to maintain a robust security posture.

## Response

To enable the AWS Security Hub, perform the following actions: Sign in to the AWS Management Console Select the specific region from the region drop-down in the top right corner, for which the alert is generated In the Navigation Panel on the left, Select 'All services' and under 'Security, Identity, & Compliance', select 'Security Hub' When you open the Security Hub console for the first time, choose 'Go to Security Hub' On the welcome page, the 'Security standards' section lists the security standards that Security Hub supports Select the check box for a standard to enable it Choose 'Enable Security Hub'
