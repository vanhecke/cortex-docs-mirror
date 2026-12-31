# IBM Cloud Event Stream is not encrypted with customer-managed key
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_EVENT_STREAMS_INSTANCE; IBM_KEY_PROTECT_REGISTRATION
Clouds: IBM_CLOUD
FID: 60000808
FType: IBM Cloud Event Stream is not encrypted with customer-managed key
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-event-stream-is-not-encrypted-with-customer-managed-key

## Description

Event Streams instances on plans that support customer-managed encryption but with no customer-managed disk encryption key and no key management registration rely on provider-managed keys, leaving message data at rest outside the organisation's cryptographic control. Event Streams retains messages on disk for the configured retention period, and those messages frequently carry transaction records, personal data or integration payloads that are sensitive in aggregate. Plans beyond the entry tiers support binding the instance to a customer-managed key, reported by the instance as its disk encryption key or recorded as a registration in the key management service. Without that binding the platform owns the key lifecycle, so rotation cannot be scheduled, access cannot be revoked during an incident, and deletion safeguards cannot be applied. An attacker who gains read access to the instance retrieves retained messages with no key barrier in the way. The consequence is that message data cannot be cryptographically erased, key usage cannot be independently audited, and separation between the workload and its key custody cannot be demonstrated. Retention windows mean historical messages remain exposed long after the events they describe. Bind the instance to a customer-managed key held in a key management service when it is created. Apply rotation and dual-authorisation deletion to the key, restrict who may read from topics, and review existing instances on eligible plans that have no customer-managed key.

## Remediation

Manual steps: IBM Event Streams Instance, IBM Key Protect Registration - Manual remediation steps: An Event stream can be encrypted with customer-managed keys only at the time of creation. Please follow the below instructions to encrypt an event stream with customer-managed keys while creating a new event stream. Log in to the IBM Cloud Console. Click on 'Catalog' on the title bar. Select 'Event Streams' from the list of products, and in the create page select the pricing plan as 'Enterprise'. Under the 'Encryption' section, select a key protect instance under the 'Select a Key Management Service instance' dropdown. Under the 'Select a disk encryption key' dropdown, select a key other than the Automatic disk encryption key. Select other configurations as per the requirements. Click on 'Create'. Make sure to transfer all the configurations/connections to the newly created Event stream before deleting the non-encrypted Event stream. Delete the vulnerable Event stream using the below instructions: Log in to the IBM Cloud Console. Go to Menu > 'Resource List', From the 'Integration' section, select the reported event stream. Click on 'Actions' button, then click on 'Delete service'. Click on 'OK' to confirm.
