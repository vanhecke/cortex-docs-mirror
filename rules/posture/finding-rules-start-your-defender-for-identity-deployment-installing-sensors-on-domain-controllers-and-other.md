# Start your Defender for Identity deployment, installing Sensors on Domain Controllers and other eligible servers.
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000298
FType: Start your Defender for Identity deployment, installing Sensors on Domain Controllers and other eligible servers. is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/start-your-defender-for-identity-deployment-installing-sensors-on-domain-controllers-and-other

## Description

Start deploying Defender for Identity by installing Sensors on Domain Controllers and other eligible servers to monitor and protect your on-premises Active Directory environment from advanced threats. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to the sensor page in Settings, you can view the already installed sensors in your environment and download the install package to deploy them on your remaining domain controllers. You will be scored as a percentage of your deployment progress.
