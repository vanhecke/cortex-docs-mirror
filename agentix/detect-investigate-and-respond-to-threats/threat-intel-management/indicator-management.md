---
description: Create, edit, search, export, and delete indicators in Cortex AgentiX.
tags:
  - cortex-agentix
---

# Indicator management

Indicators are artifacts associated with security issues and are an essential part of the case management and remediation process. They help correlate issues, create hunting operations, and enable you to easily analyze cases and reduce Mean Time to Response (MTTR).

#### Indicators

Displays a list of indicators added to Cortex AgentiX, where you can perform several indicator actions.

You can perform the following actions on the **AGENTIX Indicators** page.

| Action                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Investigate an indicator | Click on an indicator to view and take action on the indicator.                                                                                                                                                                                                                                                                                                                                                                                                   |
| Create an indicator      | <p>Indicators are added to the indicators table from feed integration or you can manually create a new indicator in the system.</p><p>When creating an indicator, in the <strong>Verdict</strong> field, you can either select a verdict or leave it blank to calculate it later by clicking <strong>Save &#x26; Enrich</strong>, which updates the indicator from enrichment sources. After you select an indicator type, you can add any custom field data.</p> |
| Edit                     | Edit a single indicator or select multiple indicators to perform a bulk edit.                                                                                                                                                                                                                                                                                                                                                                                     |
| Delete and Exclude       | <p>Delete and exclude one or more indicators from all indicator types or a subset of indicator types.</p><p>If you select the <strong>Do not add to exclusion list</strong> checkbox, the selected indicators are only deleted.</p>                                                                                                                                                                                                                               |
| Export CSV               | Export the selected indicators to a CSV file.                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Export STIX              | Export the selected indicators to a STIX file.                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Upload a STIX file       | To upload a STIX file, click the upload button (top right of the page) and add the indicators from the file to the system.                                                                                                                                                                                                                                                                                                                                        |
