# IBM Cloud Virtual Server Image for Virtual Private Cloud (VPC) using basic Provider Managed Encryption
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_VIRTUAL_SERVER_VPC_IMAGE
Clouds: IBM_CLOUD
FID: 60000765
FType: IBM Cloud Virtual Server Image for Virtual Private Cloud (VPC) using basic Provider Managed Encryption
GenFinding: yes
Tactic: TA0009 (TA0009); TA0006 (TA0006)
Tech: T1530 (T1530); T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-virtual-server-image-for-virtual-private-cloud-vpc-using-basic-provider-managed

## Description

Virtual server images relying solely on provider-managed encryption leave the underlying key material outside customer control, weakening governance over the data captured within the image. Virtual server images for a Virtual Private Cloud capture the full-disk contents of a workload, including operating system configuration, application binaries, and any data or credentials present at capture time. When encryption is set to none, the image is protected only by basic provider-managed encryption rather than a customer-managed key, so the customer cannot independently rotate, revoke, or audit the key that safeguards the image. An adversary who gains access to the image store or copies the image can extract its contents, and the customer has no ability to cut off access by disabling a controlled key. Absence of customer-managed encryption reduces the ability to contain exposure and undermines separation of duties over sensitive image data. Because images can be reused to provision new instances, any embedded secrets or sensitive files become a durable exposure point that persists across the environment. Enforcing customer-managed keys ensures encryption of image data can be centrally governed and immediately revoked, satisfying compliance mandates for control over key material. Configure all available virtual server images to use customer-managed key encryption instead of basic provider-managed encryption, backing each image with a root key stored in a key management service. Apply key rotation policies, restrict key administration through least-privilege access, and periodically review image inventory to ensure new images inherit customer-managed encryption by default.

## Remediation

Manual steps: IBM Virtual Server VPC Image - Manual remediation steps: The encryption type of the Image cannot be changed once set. If the image's encryption type is set to default (Provider Managed Encryption), Then the image must be deleted and created once again with Customer Managed Encryption To safely delete the image which has default Provider Managed encryption, follow these steps: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then select 'Images' Select the 'Image Name' reported in the alert Click on the 'Actions' dropdown Click on 'Delete'
