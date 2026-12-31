# AWS ECS Fargate task definition root user found
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ECS_TASK_DEFINITION
Clouds: AWS
FID: 60000287
FType: AWS ECS Fargate task definition root user found
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecs-fargate-task-definition-root-user-found

## Description

AWS ECS Fargate task definitions using the 'root' user present a significant security risk. Using 'root' provides excessive privileges within the container, increasing the impact of a compromise. Fargate task definitions specify the user used to run processes within the container. Using 'root' grants unrestricted access to the container's file system and resources. An attacker who compromises a container running as 'root' gains complete control, potentially impacting other containers or the underlying infrastructure. Exploiting this misconfiguration could lead to data breaches, unauthorized access to sensitive resources, or complete host takeover. The elevated privileges associated with 'root' significantly increase the potential damage from a successful attack. Therefore, using a non-root user is crucial for minimizing the attack surface and limiting the potential impact of a compromise. To mitigate this risk, utilize a dedicated, least-privileged user for each Fargate task definition. Create non-root users with only the necessary permissions to execute the application. Implement robust access control mechanisms and regularly review and update user permissions.

## Remediation

Manual steps: ECS Task Definition - Manual remediation steps: Create a task definition revision. Open the Amazon ECS console. From the navigation bar, choose the region that contains reported task definition. In the navigation pane, choose Task Definitions. On the Task Definitions page, select the box to the left of the task definition to revise and choose Create new revision with JSON. On the Create new revision of Task Definition page, change the existing Container Definitions. Under containerDefinitions, remove root from the user field and enter the non-root user you want the container to run as Verify the information and choose Update, then Create. If your task definition is used in a service, update your service with the updated task definition. For deactivate previous task definition, Go back to Task Definitions and select the original task definition family. In the Task definition: revision tab, select the older revision(s). From the Actions menu, choose Deregister and click on Deregister button in the Deregister window.
