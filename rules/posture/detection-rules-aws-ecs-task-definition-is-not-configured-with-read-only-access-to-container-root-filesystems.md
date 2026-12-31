# AWS ECS task definition is not configured with read-only access to container root filesystems
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ECS_TASK_DEFINITION
Clouds: AWS
FID: 60001451
FType: AWS ECS task definition is not configured with read-only access to container root filesystems
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecs-task-definition-is-not-configured-with-read-only-access-to-container-root-filesystems

## Description

AWS Elastic Container Service (ECS) task definitions lacking the 'readonlyRootFilesystem' parameter set to true represent a significant security misconfiguration. Containers without this setting allow modification of the root filesystem, potentially escalating a compromise. The 'readonlyRootFilesystem' parameter within an ECS task definition controls whether containers have read-only or read-write access to their root filesystem. A read-write root filesystem enables an attacker who compromises a container to modify its base files, potentially gaining persistence or extending the attack across the entire host. This could lead to data breaches, service disruptions, and complete system compromise. Impact from this misconfiguration includes unauthorized data modification, lateral movement within the environment, and persistent malware infections. Maintaining a read-only root filesystem for containers significantly limits the damage an attacker can inflict, even if a container is compromised. This is a crucial security best practice for containing attacks within isolated environments. To mitigate this, ensure all ECS task definitions explicitly set the 'readonlyRootFilesystem' parameter to 'true' for every container definition. Regularly audit existing task definitions to identify and remediate any that lack this setting or have it set to 'false'. Implement automated checks as part of your CI/CD pipeline to enforce this configuration.

## Remediation

Manual steps: ECS Task Definition - Manual remediation steps: To limit ECS task definitions to read-only access to root filesystems, perform the following actions: Sign into the AWS console and navigate to the Amazon ECS console In the navigation pane, choose 'Task definitions' Choose the task definition that is reported Select 'Create new revision', and then click on 'Create new revision' On the 'Create new task definition revision' page, select the container with Read-only root file system disabled Under the 'Read-only root file system' section, enable 'Read only' Specify the remaining configuration as per the requirements Choose 'Create'
