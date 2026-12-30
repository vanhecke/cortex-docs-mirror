# Query Builder templates

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Build XQL queries > Query Builder templates
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/query-builder-templates
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/query-builder-templates
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/query-builder-templates
Applies to: Cortex XSIAM, Cortex AgentiX
Products: cortex-xsiam
Summary: Use Cortex XSIAM Query Builder templates to query datasets without writing XQL.

You can use the Query Builder templates to create effective queries without using the Cortex Query Language (XQL).

From XQL Search, you can select the following templates:

* **Basic**: Search by IP address, host name, user name, and domain.
* **Free text**: Search for a free text string.

The templates are set up with predefined filtering fields and fieldsets that are specific to the template type. You can specify values for the default fields and add any other required fields to refine and adapt your search. The Query Builder templates support any filtering fields from the Cortex Data Model (XDM) schema.

> **Note:** ### Tip
>
> **Note:** To get started with queries, you can run an empty template query with no values specified. The query results will include all of the fields in the template specific fieldset. Based on the query results, you can run subsequent queries to narrow down your search.
