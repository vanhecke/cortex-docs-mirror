# Copy CWP configurations
> Copy supported CWP configurations from Prisma Cloud.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/upgrade-from-prisma-cloud-to-cortex-cloud/copy-content/copy-cwp-configurations, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/upgrade-from-prisma-cloud-to-cortex-cloud/copy-content/copy-cwp-configurations

### Policies and their asset groups

When you copy **Policies and Their Asset Groups** in the Upgrade Helper, the Prisma Cloud Custom Rules and their Collections are copied as Policies and their Asset Groups in Cortex.

Prisma Cloud Runtime Rules for vulnerabilities and compliance are copied to equivalent Cortex Policies for vulnerabilities, malware, and misconfiguration.

Policy scope is handled as follows:

* Each Prisma Cloud rule has a scope of one or more Collections.
* The Cortex policies are scoped to Asset Groups with properties that match as closely as possible to the relevant Collections.

#### Verify copied rules

After you follow the steps listed in **Copy configurations**, navigate to **Posture Management** → **Rules & Policies** → **Cloud Workload** to view the list of rules that were copied.
