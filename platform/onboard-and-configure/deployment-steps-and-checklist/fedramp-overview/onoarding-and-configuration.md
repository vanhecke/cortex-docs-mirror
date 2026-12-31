# Onboarding & configuration
> Configure Cortex for a FedRAMP deployment.
Applies to: CLOUD-PM CLOUD-RT DSPM
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/fedramp-overview/onoarding-and-configuration, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/fedramp-overview/onoarding-and-configuration, data-security-documentation/onboard-and-configure/fedramp-onboarding/onboarding-and-configuration

To implement a government-authorized environment, specific steps must be taken during the setup process:

1. **Onboarding**: Use the cloud onboarding wizard to connect a Government Cloud Service Provider (CSP) environment to Cortex.
2. **Environment selection**: During configuration, select the **Government** option in the Environment menu to ensure the tenant adheres to federal security standards.
3. **Scan mode**: You can select **Cloud Scan** or **Scan with Outpost**.

[only CLOUD-PM CLOUD-RT]

**Note:**
Note: If you choose an outpost scan, you must select an outpost that has the environment type defined as Government to maintain compliance and connectivity.

[/only]

[only DSPM]

    If you choose an outpost scan, you must select an outpost that has the environment type defined as Government to maintain compliance and connectivity.

[/only]
