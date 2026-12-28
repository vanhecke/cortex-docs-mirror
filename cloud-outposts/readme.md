---
tags:
  - cortex-cloud
---

# Cortex Cloud Outposts

This document outlines concepts and configurations for deploying and using outposts in customer-managed cloud environments with outpost scan mode. The emphasis is on the security and operational architecture of the core scanning platform capabilities, such as Agentless Disk Scanning (ADS), Data Security Posture Management (DSPM), and Registry Scanning. The document does not focus on other capabilities, such as serverless scanning.

| _**​This document contains confidential information and must only be shared pursuant to a Non-Disclosure Agreement (NDA). The contents of this document are intended solely for the recipient's use and may not be shared or reproduced without prior authorization.**_ |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

## **Document change log**

<table data-header-hidden><thead><tr><th width="149.89996337890625"></th><th width="171"></th><th></th></tr></thead><tbody><tr><td><strong>Version</strong></td><td><strong>Date</strong></td><td><strong>Changes</strong></td></tr><tr><td>1.2</td><td>November 15, 2026</td><td>Added BYOA and BYON content including an “Outpost customization” section covering BYOA (Azure only) and BYON, “Determine Level of Customization” planning subsection comparing standard, BYOA, and BYON.<br>New terminology: standard outpost, custom outpost, BYOA, BYON</td></tr><tr><td>1.1</td><td>Sep 2, 2026</td><td>Added General Architecture diagram and section. New resource reference. Links now point to updated permission descriptions in the main Help Center portal. New cross-provider terminology table. Other updates: Fixed discrepancy regarding bucket retention policy expiration. Mentioned CSP terms are now either generic (using the terms in the new cross-provider terminology table) or explicitly mentioned according to CSP.</td></tr><tr><td>1.0</td><td>December 8 2025</td><td>GA version</td></tr></tbody></table>
