# Correlation Rules

Path: Cortex Cloud APIs > Cortex Platform > Correlation Rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/correlation-rules
Part: 2 of 6
## Get Correlation Rules

> Return a list of correlation rules. You can return all correlation rules or filter results. You can also return extended results with all details included.> \
> - The response is concatenated using AND condition (OR is not supported).> \
> - The maximum result set size is >100.> \
> - Offset is the zero-based number of incidents from the start of the result set.> \
>> \
> **Note:** This endpoint only returns custom correlation rules, such as rules created in the UI or through the API. Correlation rules installed from content packs (Marketplace) aren't returned.> \
>> \
> Requires the granular RBAC permission for this feature.> 

