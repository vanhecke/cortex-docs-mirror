# Azure VPN is not configured with cryptographic algorithm

ID: posture/detection-rules-azure-vpn-is-not-configured-with-cryptographic-algorithm
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Virtual Machines using VPN gateways configured without specifying cryptographic algorithms are vulnerable to attacks. Failure to define custom IPsec/IKE policies with strong cryptographic algorithms leaves the VPN gateway susceptible to exploitation using weaker, easily cracked cipher suites. Azure VPN Gateways utilize IPsec and IKE protocols for secure communication. The default algorithm settings might not meet the organization's security requirements or compliance standards. Attackers could exploit weaker algorithms to intercept or decrypt VPN traffic, leading to data breaches and unauthorized access. A misconfiguration in VPN gateway cryptographic settings results in significant security risks, including data breaches, unauthorized access to sensitive resources, and potential compliance violations. Implementing strong cryptographic algorithms ensures data confidentiality and integrity, protecting the organization from various attacks and fulfilling regulatory mandates. To mitigate this risk, enforce a policy mandating the use of strong cryptographic algorithms like AES-256 and SHA-256 within custom IPsec/IKE policies for all Azure VPN gateways. Regularly review and update these policies to incorporate the latest security best practices and address emerging threats.

## Response

Follow Microsoft Azure documentation and setup your respective VPN connections using strong recommended cryptographic requirements. FMI: https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-compliance-crypto#cryptographic-requirements
