# Certificate validation disabled within Ansible DNF module misconfiguration detected in code

ID: appsec/appsec2_ansible_6
Severity: Medium
Tags: cortex-cloud, appsec

This rule detects whether the dnf module in Ansible disables certificate validation when making HTTPS requests. Disabling certificate validation can potentially expose the system to various security vulnerabilities, including man-in-the-middle attacks.

## Response

Module: dnf Attribute: validate_certs To mitigate this risk, ensure that the `validate_certs`` attribute in your Ansible dnf tasks is either left at its default value (true) or explicitly set to 'true'. This ensures that SSL/TLS certificates are verified during connections, maintaining the security of HTTPS communication. Secure Code Example: In this example, setting validate_certs to 'true', ensures secure HTTPS communication during package management operations. - name: Example ansible.builtin.dnf: name: nginx state: latest validate_certs: true
