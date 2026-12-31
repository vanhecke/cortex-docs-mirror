# AWS root account configured with Virtual MFA
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_VIRTUAL_MFA_DEVICE
Clouds: AWS
FID: 60000120
FType: AWS root account configured with Virtual MFA
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1556.006 (T1556.006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-root-account-configured-with-virtual-mfa

## Description

AWS root accounts lacking hardware multi-factor authentication (MFA) present a significant security risk. Root accounts possess unrestricted access to all AWS resources, making them prime targets for attackers. Compromising a root account grants complete control over the entire cloud environment. The AWS root account's configuration utilizes Virtual MFA instead of the recommended hardware MFA. Virtual MFA, while offering some security, is susceptible to various attacks targeting the virtual device or its associated software. This misconfiguration leaves the root account vulnerable to unauthorized access and potential account takeover, facilitating data breaches and service disruptions. A compromised root account results in complete control of the AWS environment, leading to data exfiltration, unauthorized resource modification, and significant financial losses. Hardware MFA provides stronger security by relying on a physically secured device, reducing the attack surface compared to software-based virtual MFA. To remediate this misconfiguration, immediately enable hardware MFA for the root account. This involves registering a hardware MFA device (such as a YubiKey or similar) with the AWS account. Additionally, enforce a strong password policy for the root account and implement least privilege access principles, restricting access to only necessary resources.

## Remediation

Manual steps: AWS IAM Virtual MFA Device - Manual remediation steps: To manage MFA devices for your AWS account, you must use your root user credentials to sign in to AWS. You cannot manage MFA devices for the root user while signed in with other credentials. Sign in to the AWS Management Console with your root user credentials Go to IAM Do one of the following: Option 1: Choose Dashboard, and under Security Status, expand Activate MFA on your root account. Option 2: On the right side of the navigation bar, select your account name, and then choose My Security Credentials. If necessary, choose Continue to Security Credentials. Then expand the Multi-Factor Authentication (MFA) section on the page. Choose Manage MFA or Activate MFA, depending on which option you chose in the preceding step. In the wizard, choose A hardware MFA device and then choose Next Step. If you have U2F security key as hardware MFA device, choose U2F security key and click on Continue. Next plug the USB U2F security key, when setup is complete click on Close. If you have any other hardware MFA device, choose Other hardware MFA device option In the Serial Number box, type the serial number that is found on the back of the MFA device. In the Authentication Code 1 box, type the six-digit number displayed by the MFA device. You might need to press the button on the front of the device to display the number. Wait 30 seconds while the device refreshes the code, and then type the next six-digit number into the Authentication Code 2 box. You might need to press the button on the front of the device again to display the second number. Choose Next Step. The MFA device is now associated with the AWS account. Important: Submit your request immediately after generating the authentication codes. If you generate the codes and then wait too long to submit the request, the MFA device successfully associates with the user but the MFA device becomes out of sync. This happens because time-based one-time passwords (TOTP) expire after a short period of time. If this happens, you can resync the device.
