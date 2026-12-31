# IBM Cloud VPN Connections for VPC has an IPsec policy that have Perfect Forward Secrecy (PFS) disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_NETWORKING_VPN_GATEWAY; IBM_NETWORKING_VPN_IPSEC_POLICY
Clouds: IBM_CLOUD
FID: 60000766
FType: IBM Cloud VPN Connections for VPC has an IPsec policy that have Perfect Forward Secrecy (PFS) disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-vpn-connections-for-vpc-has-an-ipsec-policy-that-have-perfect-forward-secrecy-pfs

## Description

An IBM Cloud VPN gateway for VPC establishes IPsec tunnels to remote networks, and each connection references an IPsec policy that fixes the cryptographic parameters of the tunnel. Perfect Forward Secrecy is one of those parameters. When enabled it performs a fresh Diffie-Hellman exchange for each rekey, so every session key is derived independently of the long-term key material. This policy identifies available VPN gateways whose connections use an IPsec policy with Perfect Forward Secrecy disabled. The check matches gateway connections against IPsec policies whose pfs attribute reads disabled and reports the gateways that use them. Without Perfect Forward Secrecy every session key is derived from the same long-term secret, so recovering that secret once decrypts all traffic protected by it, including traffic captured and stored months earlier. An adversary able to record encrypted tunnel traffic can therefore wait, obtain the key later through compromise of a gateway or a configuration backup, and retrospectively read everything. Enabling the feature bounds that exposure to a single rekey interval, which is the property that makes recorded traffic worthless to a future attacker. As a remediation, edit the IPsec policy so that Perfect Forward Secrecy specifies a Diffie-Hellman group such as group_14 or stronger, then confirm the VPN connections renegotiate successfully. Verify that the peer device supports the chosen group before applying the change, since a mismatch prevents the tunnel from establishing.

## Remediation

Manual steps: IBM Networking VPN Gateway, IBM Networking VPN IPSEC Policy - Manual remediation steps: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'VPNs' Select the 'Site-to-site gateways' and select the gateway reported in the alert. In the Gateway 'Overview' page, under 'VPN connections', please note down the 'IPsec policy' name for each connection From left navigation pane select 'VPNs', under 'Site-to-site gateways' select 'IPsec policies'. Select required region, and perform below steps for all above noted down IPsec policies. For each policy click on 'elipsis' menu icon on the right and select 'Edit'. In 'Edit IPsec policy' page, slide the 'Perfect Forward Secrecy' feature to enabled. Click on 'Save'
