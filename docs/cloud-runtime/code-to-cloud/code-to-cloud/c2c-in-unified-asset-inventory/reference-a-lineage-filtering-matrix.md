# Reference A: Lineage filtering matrix

Path: Cortex Cloud Runtime Security > code-to-cloud > Code-to-Cloud > C2C in Unified Asset Inventory > Reference A: Lineage filtering matrix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/code-to-cloud/code-to-cloud/c2c-in-unified-asset-inventory/reference-a-lineage-filtering-matrix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/code-to-cloud/code-to-cloud/c2c-in-unified-asset-inventory/reference-a-lineage-filtering-matrix
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-to-cloud/code-to-cloud/c2c-in-unified-asset-inventory/reference-a-lineage-filtering-matrix
Applies to: Cortex Cloud
Products: cortex-cloud, cortex-cloud-runtime

Before applying filters, ensure you use the correct **Class** filter. Use this matrix to isolate assets at specific trace stages.

**Code assets with no forward trace (untraced)**
- Target class: Code
- Operator: Not Contains
- Values to select: Build, Deploy, Runtime
- Value logic: OR
- What this reveals: Code assets whose lineage stops at the code level. These assets are candidates for onboarding.

**Code assets traced beyond code (traced)**
- Target class: Code
- Operator: Contains
- Values to select: Build, Deploy, Runtime
- Value logic: OR
- What this reveals: Code assets traced to build, deployment, or runtime.

**Code assets stopping at build**
- Target class: Code
- Operator: Contains
- Values to select: Build
- Value logic: —
- What this reveals: Code assets traced to build pipelines, but no further.

**Code assets stopping at deploy**
- Target class: Code
- Operator: Contains
- Values to select: Deploy
- Value logic: —
- What this reveals: Code assets traced to registries or deployments, but not runtime.

**Code assets traced to production (fully traced)**
- Target class: Code
- Operator: Contains
- Values to select: Runtime
- Value logic: —
- What this reveals: Code assets with verified end-to-end Code-to-Cloud lineage.

**Workloads with no backward trace (untraced)**
- Target class: Compute
- Operator: Not Contains
- Values to select: Build, Code, Deploy
- Value logic: OR
- What this reveals: Active cloud workloads with no backward lineage.

**Workloads traced beyond runtime (traced)**
- Target class: Compute
- Operator: Contains
- Values to select: Build, Code, Deploy
- Value logic: OR
- What this reveals: Workloads traced to a deployment registry, pipeline, or repository.

**Workloads stopping at deploy**
- Target class: Compute
- Operator: Contains
- Values to select: Deploy
- Value logic: —
- What this reveals: Workloads traced to a container image, but not a pipeline or repository.

**Workloads stopping at build**
- Target class: Compute
- Operator: Contains
- Values to select: Build
- Value logic: —
- What this reveals: Workloads traced to a build pipeline, but not source code.

**Workloads traced to source code (fully traced)**
- Target class: Compute
- Operator: Contains
- Values to select: Code
- Value logic: —
- What this reveals: Workloads traced back to their originating VCS repositories.
