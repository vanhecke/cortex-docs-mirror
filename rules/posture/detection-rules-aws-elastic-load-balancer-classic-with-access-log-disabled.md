# AWS Elastic Load Balancer (Classic) with access log disabled

ID: posture/detection-rules-aws-elastic-load-balancer-classic-with-access-log-disabled
Severity: Informational
Type: Detection
MITRE: T1685.002 (T1685.002) (T1685.002)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Classic Elastic Load Balancers lacking access logs present a significant security risk. Disabling access logs prevents the logging of crucial information about requests to the load balancer. Classic Load Balancers route traffic to backend instances. Without access logs, security events like unauthorized access attempts, data exfiltration, or application-level attacks go undetected. Attackers can exploit this lack of visibility to remain undetected, potentially leading to a data breach or service disruption. The impact of this misconfiguration is a substantial reduction in security monitoring capabilities. Detailed request information, essential for threat detection, incident response, and security auditing, is unavailable. Enabling access logs provides comprehensive visibility into load balancer traffic, enabling quicker identification and response to security incidents. Mitigate this risk by enabling access logging on all Classic Elastic Load Balancers. Regularly review the access logs for suspicious activity. Configure appropriate monitoring and alerting mechanisms to promptly detect and respond to potential security threats.

## Response

Manual steps: AWS Classic Load Balancer - Manual remediation steps: To enable access logging for Elastic Load Balancer (Classic), follow below mentioned URL: https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/enable-access-logs.html
