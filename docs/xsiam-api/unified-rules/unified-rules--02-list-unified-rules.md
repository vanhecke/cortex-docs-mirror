# Unified Rules

Path: Cortex XSIAM APIs > Unified Rules
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/unified-rules/unified-rules
Part: 2 of 9
## List unified rules

> Returns a paginated list of all unified rule pairs. Each item in the response contains both the linked AppSec and Cloud Security rule details.\
> \
> The top-level `id` field in each result is always the **AppSec rule ID**. Use this ID for all subsequent GET, PUT, and DELETE operations on a specific unified rule.\
> \
> Use the `nextOffset` field in the response to retrieve the next page of results. When `nextOffset` is `null`, there are no more results.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Some APIs also require the AppSec add-on. 

