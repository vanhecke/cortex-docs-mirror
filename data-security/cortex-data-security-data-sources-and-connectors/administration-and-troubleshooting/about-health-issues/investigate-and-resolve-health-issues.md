---
description: >-
  Investigate and resolve ingestion, collection, correlation, and automation
  health issues in Cortex Data Security.
tags:
  - cortex-data-security
---

# Investigate and resolve health issues

The following tasks explain how to investigate and resolve health issues. You can see health issues on the following pages:

* Go to Settings → Health Issues
* Go to Cases & Issues → Issues and change the table view to Health Domain.

### **Investigate data ingestion errors**

A data ingestion issue identifies disruption in the data ingestion pipeline. For example, a data source is not sending logs, or there is a significant drop in log collection compared to the calculated ingestion baseline.

1. Identify the error: Type = Ingestion.
2.  Right-click and select Investigate in XQL query.

    XQL Search opens and runs a prefilled query to display related data ingestion metrics entries.
3.  Review the query results.

    The results provide context for the issue and the events leading up to it. For more information about data ingestion metrics and setting up correlation rules with your own data ingestion logic, see [Monitor data ingestion health](https://docs-cortex.paloaltonetworks.com/r/5CAbsl8idaK8R43ZLhoTOw/55Th_nTIfRWjm40B_CbKyg).
4.  Investigate data collector errors. Return to the Health Issues page, right-click the issue, and select Pivot to views → View collector details.

    Depending on the type of collector in error, the relevant data collector settings page opens, filtered by data collector.

### **Investigate automation errors**

Automation issues identify potential misconfigurations in automations, enabling you to take a proactive approach to fixing misconfiguration issues before they affect system performance.

1. Identify the error: Type = Automation.
2. Click the automation health issue to view the details of the related case or component.
3. Based on the details of the automation health issue, review any related automations, such as playbooks and integrations, for possible misconfigurations.

<br>
