# Global password requirements

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Deployment steps > Activate Cortex XSIAM > Global password requirements
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/global-password-requirements
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/activate-cortex-cloud/global-password-requirements
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/activate-cortex-cloud/global-password-requirements
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/onboard-cortex-xdr/deployment-steps/activate-cortex-xdr/global-password-requirements
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/onboard-cortex-agentix/deployment-steps/activate-cortex-agentix/global-password-requirements
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex AgentiX
Summary: Learn the global password requirements for Cortex XSIAM.

Cortex XSIAM has standardized password security requirements to ensure a consistent and secure user experience.

Unless otherwise specified for a specific feature (such as external third-party connectors), all internal password fields in Cortex XSIAM must meet the following minimum security requirements.

* **Length**:
  * Human identities: 15 to 64 characters.
  * Uninstall password: 15 to 32 characters.
  * Non-human/service identities: 20 to 64 characters.
* **Complexity**: Must contain at least one of each:
  * Lower-case letter (a-z)
  * Upper-case letter (A-Z)
  * Number (0-9)
  * Special character from the set: !@#%
* **Strength indicator**: A visual strength meter appears once the minimum complexity requirements are met to provide further guidance on password entropy.
