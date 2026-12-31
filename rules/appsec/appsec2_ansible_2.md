# HTTPS url not used with Ansible get_url module misconfiguration detected in code
RuleID: APPSEC2_ANSIBLE_2
Sev: MEDIUM
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Ansible
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-ansible-2

## Impact

This rule detects whether HTTPS URLs are used in the Ansible get_url module to ensure secure data transmission. Using HTTPS encrypts the data transmitted, providing confidentiality and integrity. It verifies that the tasks interact with URLs over a secure channel.

## How to Fix

Module: get_url Attribute: url To align with this rule, make sure that all tasks using the get_url module specify URLs that start with "https://". This practice ensures that the data is transferred over an encrypted connection. Secure Code Example: In this example, by ensuring that URLs in your Ansible playbooks' get_url tasks start with 'https://', the security of your data transfer is enhanced. - name: Example ansible.builtin.get_url: url: "https://example.com/file.tar.gz" dest: "/tmp/file.tar.gz"
