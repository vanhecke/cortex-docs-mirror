# OCI Security List allows all traffic on SSH port (22)

ID: posture/detection-rules-oci-security-list-allows-all-traffic-on-ssh-port-22
Severity: Medium
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unrestricted inbound traffic on port 22 to Oracle Cloud Infrastructure (OCI) Virtual Machines via security lists presents a significant security risk. This allows unauthorized access to the instances, potentially leading to data breaches or complete server compromise. The OCI security list controls network traffic to Virtual Machines. By default, all traffic is denied. Allowing unrestricted ingress on port 22, the default SSH port, bypasses this security mechanism. Attackers can easily scan for open port 22 and attempt brute-force attacks or exploit known vulnerabilities to gain unauthorized access. The impact of this misconfiguration is severe. Successful exploitation grants attackers complete control over the Virtual Machine, including access to sensitive data and the potential to launch further attacks against other resources within the environment. Restricting access to port 22 minimizes the attack surface and strengthens the overall security posture. To mitigate this, explicitly allow inbound SSH traffic only from trusted IP addresses or networks in your OCI security list. Regularly review and update your security lists, ensuring that only necessary traffic is allowed. Consider using bastion hosts for secure remote access to Virtual Machines and employing multi-factor authentication for added security.

## Response

Manual steps: OCI Networking Security List - Manual remediation steps: Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Go to section 'Security rules'. Navigate to Ingress Rules. If you want to add a rule, click Add Ingress Rules If you want to delete an existing rule, click the Actions icon (three dots), and then click Remove. If you wanted to edit an existing rule, click the Actions icon (three dots), and then click Edit.
