# IBM Cloud Secrets Manager certificate not configured with automatic rotation
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_SECRETS_MANAGER_SECRET
Clouds: IBM_CLOUD
FID: 60000919
FType: IBM Cloud Secrets Manager certificate not configured with automatic rotation
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-secrets-manager-certificate-not-configured-with-automatic-rotation

## Description

Secrets Manager certificates without automatic rotation depend on manual renewal, and a certificate that is allowed to expire breaks the service that presents it or drives operators to insecure workarounds. Private and public certificates are issued with a fixed validity period and must be replaced before it elapses. With automatic rotation enabled, the service requests a replacement and makes the new material available ahead of expiry. Without it, renewal relies on someone tracking the date and acting in time. Long-lived certificates also extend the value of a stolen private key: an attacker holding the key can impersonate the service, terminate connections and decrypt or alter traffic for as long as the certificate remains valid, and rotation is the mechanism that bounds that window. Expiry causes outages that are abrupt and often arrive out of hours, and the pressure to restore service encourages shortcuts such as disabling verification or reusing the existing key. Each missed rotation increases the time a compromised key stays useful, so the exposure grows quietly with the age of the certificate rather than appearing as a discrete event. Enable automatic rotation on active private and public certificates with a rotation interval shorter than the validity period. Confirm that consuming workloads reload renewed material without manual intervention, alert on upcoming expiry as a safety net, and review certificates that remain on manual renewal.

## Remediation

Manual steps: IBM Secrets Manager Secret - Manual remediation steps: To set a rotation policy for a certificate, follow the below steps: Log in to the IBM Cloud Console Click on the menu icon and navigate to 'Resource list', From the list of resources, select the secret manager instance in which the reported secret resides under the security section. Select the secret. Under the 'Rotation' tab, enable 'Automatic secret rotation'. Set 'Rotation Interval' according to the requirements. Click on 'Update'. Note: Imported certificates cannot be set with an automatic rotation policy; they have to be re-imported before expiration.
