# AWS account security contact information is not set
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_ACCOUNT_MANAGEMENT_ALTERNATE_CONTACT
Clouds: AWS
FID: 60000850
FType: AWS account security contact information is not set
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-account-security-contact-information-is-not-set

## Description

AWS accounts lacking configured security contact information pose a significant risk. Without this information, AWS cannot effectively communicate critical security advisories, potentially delaying incident response and increasing the impact of security incidents. The AWS Security Hub service and its notification settings are central to this issue. Failure to properly configure security contact information prevents AWS from sending alerts regarding potential misconfigurations, compromises, or suspicious activities within the account. This lack of communication creates a window of opportunity for attackers to exploit vulnerabilities and maintain a foothold undetected. The impact of this misconfiguration could be severe, ranging from delayed incident response and remediation to data breaches and significant financial losses. Prompt notification enables faster resolution of security issues, minimizing potential damage and compliance violations. Establishing a dedicated security contact ensures that alerts reach the appropriate personnel immediately. To mitigate this risk, ensure that dedicated security contact information, including email addresses and phone numbers, is configured within the AWS account's Security Hub settings. Regularly verify the accuracy and accessibility of this contact information to guarantee continuous communication from AWS regarding security-related matters.

## Remediation

Refer to the following link to add or edit the alternate contacts for any AWS account in your organization https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-contact-alternate.html
