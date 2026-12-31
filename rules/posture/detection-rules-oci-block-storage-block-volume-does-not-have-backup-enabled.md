# OCI Block Storage Block Volume does not have backup enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_BLOCK_STORAGE_VOLUME
Clouds: OCI
FID: 60000482
FType: OCI Block Storage Block Volume does not have backup enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-block-storage-block-volume-does-not-have-backup-enabled

## Description

Oracle Cloud Infrastructure (OCI) Block Storage volumes lacking backup enablement pose a significant data loss risk. Data loss can severely impact business operations and lead to financial losses, reputational damage, and regulatory non-compliance. The OCI Block Storage service allows users to create and manage block volumes. However, without explicitly enabling backups, these volumes are susceptible to irreversible data loss from accidental deletion, hardware failure, or malicious activity. An attacker could potentially delete critical volumes, leading to a complete loss of data. Such misconfiguration could result in significant downtime, data recovery challenges, and financial penalties. Maintaining regular backups ensures business continuity and disaster recovery capabilities. Implementing a robust backup strategy minimizes the impact of data loss events, enabling rapid recovery and mitigating operational disruptions. To mitigate this risk, enable automatic backups for all OCI Block Storage volumes. Regularly verify the backup configuration and ensure backups are successfully created and stored securely. Consider implementing a backup retention policy to maintain appropriate versions of data. For volumes within volume groups, appropriate alternative protection measures should be applied.

## Remediation

Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Click on Edit button Select the Backup Policy from the Backup Policies section as appropriate Click Save Changes
