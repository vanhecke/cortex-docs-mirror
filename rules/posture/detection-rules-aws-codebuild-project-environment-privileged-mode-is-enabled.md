# AWS CodeBuild project environment privileged mode is enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CODEBUILD_PROJECT
Clouds: AWS
FID: 60000818
FType: AWS CodeBuild project environment privileged mode is enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-codebuild-project-environment-privileged-mode-is-enabled

## Description

AWS CodeBuild projects with privileged mode enabled pose a significant security risk. Enabling privileged mode grants the build process unrestricted access to the host system, including the Docker daemon. CodeBuild projects utilize container environments for building software. The privileged mode setting within these environments allows containers to access all host system devices and resources. Disabling this mode restricts container access to only necessary resources, mitigating the risk of unauthorized access or modification of the host system. An attacker could exploit a compromised build process running in privileged mode to gain complete control of the host system. A misconfiguration allowing privileged mode could lead to data breaches, system compromise, and resource exhaustion. Restricting access to host resources ensures that even if a build process is compromised, the damage is limited. Best practices dictate limiting privileges to only what's necessary, adhering to the principle of least privilege. To mitigate this risk, disable privileged mode on all CodeBuild projects unless strictly required for building Docker images. Regularly review project configurations to ensure privileged mode is only enabled where essential. Implement strong access controls and monitor build processes for suspicious activity.

## Remediation

Manual steps: AWS CodeBuild Project - Manual remediation steps: To disable the Privileged mode for the CodeBuild project: Log in to the AWS Management Console. In the console, select the specific region from the region drop-down in the top right corner, for which the alert is generated. Navigate to 'Developer Tools' from the 'Services' dropdown and select the 'CodeBuild'. In the navigation pane, choose 'Build projects'. Select the reported Build project and Click on 'Edit' button. On the Edit project page, expand the 'Additional configuration' under the Environment section. Uncheck the checkbox 'Enable this flag if you want to build Docker images or want your builds to get elevated privileges.' under the 'Privileged' section. When you have finished changing your CodeBuild environment configuration, click 'Update Project'.
