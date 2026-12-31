# IBM Cloud MySQL Database network access is not restricted to a specific IP range
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_MYSQL_DEPLOYMENT
Clouds: IBM_CLOUD
FID: 60000777
FType: IBM Cloud MySQL Database network access is not restricted to a specific IP range
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-mysql-database-network-access-is-not-restricted-to-a-specific-ip-range

## Description

IBM Cloud Databases for MySQL supports an IP allowlist that restricts which source addresses may open a connection to the deployment. The allowlist is held in allowedListIPAddresses, and each entry names a single address or CIDR range. An empty allowlist applies no source restriction at all, and an entry of 0.0.0.0/0 explicitly permits every address. This policy identifies MySQL deployments whose network access is not restricted to a specific IP range. A deployment qualifies when its allowlist is empty, or when the allowlist contains an entry of 0.0.0.0/0, since both configurations permit connections from any source address. An unrestricted allowlist removes the network control that would otherwise limit who can even attempt authentication against the database. Credential stuffing, brute force and exploitation of engine flaws all become available to any host that can route to the endpoint, rather than to the small set of application servers that legitimately need access. The allowlist is the layer that contains the damage when a credential leaks, so without it a stolen password is immediately usable from anywhere rather than only from inside an approved network. As a remediation, add allowlist entries for the specific addresses or CIDR ranges used by the application servers and administrative hosts that require database access, and remove any 0.0.0.0/0 entry. Review the allowlist whenever application infrastructure changes so that it does not accumulate stale ranges.

## Remediation

Manual steps: IBM MySQL Deployment - Manual remediation steps: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'Resource list', from the list of resources select MySQL database reported in the alert. Refer below URL for setting allowlist IP addresses : https://cloud.ibm.com/docs/cloud-databases?topic=cloud-databases-allowlisting&interface=ui#set-allowlist-ui Please remove IP address starting with '0.0.0.0' if any added already in the allow list and make sure to add IP address other than '0.0.0.0'.
