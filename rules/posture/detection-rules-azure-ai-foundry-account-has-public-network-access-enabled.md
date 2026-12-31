# Azure AI Foundry Account Has Public Network Access Enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_AI_FOUNDRY_ACCOUNT
Clouds: AZURE
FID: 60001552
FType: Azure AI Foundry account has public network access enabled
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-ai-foundry-account-has-public-network-access-enabled

## Description

An Azure AI Foundry account is configured with public network access enabled and either no restricting firewall rules or no network ACL default-deny policy. Azure AI Foundry accounts host generative AI models, agents, and connected data sources. When 'publicNetworkAccess' is 'Enabled' and 'networkAcls.defaultAction' is missing or set to 'Allow', the service endpoint is reachable from the public internet. Although authentication is still required to invoke the API, this configuration increases the attack surface and the risk of credential brute-forcing, prompt-injection probing, and potential model abuse or data exfiltration if credentials are compromised.

## Remediation

Manual steps: Azure AI Foundry Account - Disable public network access via the Azure Portal: Sign in to the Azure Portal. In the top search bar, search for and select Azure AI Foundry. Select the {entity} account. In the left menu, under Resource Management, select Networking. Under Firewalls and virtual networks, select Disabled to block all public access, or select Selected Networks and Private Endpoints and add only the trusted IP ranges and virtual networks that require access. Click Save to apply the changes. CLI code: Azure AI Foundry Account - Disable public network access via Azure CLI: az resource update --resource-group {entity} --name {entity} --resource-type Microsoft.CognitiveServices/accounts --set properties.publicNetworkAccess=Disabled Azure AI Foundry Account - Restrict public access to trusted networks via Azure CLI. This leaves the public endpoint enabled but sets the network ACL default action to Deny, so only whitelisted IP ranges and virtual networks can reach the account. Replace with your trusted source and add more rules as needed before applying the Deny default action: az cognitiveservices account network-rule add --resource-group {entity} --name {entity} --ip-address <trusted-ip-or-cidr> az resource update --resource-group {entity} --name {entity} --resource-type Microsoft.CognitiveServices/accounts --set properties.networkAcls.defaultAction=Deny
