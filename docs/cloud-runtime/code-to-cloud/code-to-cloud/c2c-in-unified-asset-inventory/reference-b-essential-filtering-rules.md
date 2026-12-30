# Reference B: Essential filtering rules

Path: Cortex Cloud Runtime Security > code-to-cloud > Code-to-Cloud > C2C in Unified Asset Inventory > Reference B: Essential filtering rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/code-to-cloud/code-to-cloud/c2c-in-unified-asset-inventory/reference-b-essential-filtering-rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/code-to-cloud/code-to-cloud/c2c-in-unified-asset-inventory/reference-b-essential-filtering-rules
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-to-cloud/code-to-cloud/c2c-in-unified-asset-inventory/reference-b-essential-filtering-rules
Applies to: Cortex Cloud
Products: cortex-cloud, cortex-cloud-runtime

When constructing Unified Asset Inventory filters, follow these rules to avoid blank tables.

## Rule 1: The Boolean AND trap

When selecting multiple values in **Development Cycle Stages**, use the **OR** operator.

The system assigns each asset one furthest-reached stage. An asset cannot simultaneously have **Build** and **Runtime** as its furthest stage. Using **AND** returns an empty table.

## Rule 2: Empty (`NULL`) values represent untraced assets

A blank **Development Cycle Stages** field means the periodic background job has not calculated lineage yet.

> **Note:** An untraced **Not Contains** filter cannot match blank fields before the tracing job runs. The Code-to-Cloud Coverage dashboard counts empty or `NULL` values as untraced.
