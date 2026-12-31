# AWS ECS task definition elevated privileges enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ECS_TASK_DEFINITION
Clouds: AWS
FID: 60000288
FType: AWS ECS task definition elevated privileges enabled
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1611 (T1611)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecs-task-definition-elevated-privileges-enabled

## Description

ECS task definitions with the 'Privileged' parameter set to 'true' grant containers excessive privileges on the host instance, increasing the risk of compromise. The 'Privileged' parameter in AWS ECS task definitions allows containers root-level access to the host. If compromised, an attacker could escape the container's isolation and gain control of the underlying host, potentially impacting other containers or the entire EC2 instance. This misconfiguration severely undermines the security of the ECS environment. Exploiting this misconfiguration could lead to data breaches, unauthorized access to sensitive resources, and complete system compromise. Maintaining least privilege is crucial for minimizing the impact of a potential breach. Restricting container privileges reduces the attack surface and limits the damage a compromised container can inflict. To mitigate this risk, ensure the 'Privileged' parameter is set to 'false' for all ECS task definitions unless absolutely necessary. Regularly review task definitions and apply the principle of least privilege. Implement robust monitoring and alerting to detect and respond promptly to suspicious activity.

## Remediation

Manual steps: ECS Task Definition - Manual remediation steps: Create a task definition revision. Open the Amazon ECS console. From the navigation bar, choose the region that contains reported task definition. In the navigation pane, choose Task Definitions. On the Task Definitions page, select the box to the left of the task definition to revise and choose Create new revision with JSON. On the Create new revision of Task Definition page, change the existing Container Definitions. Under containerDefinitions, change the privileged field to false. Verify the information and choose Update, then Create. If your task definition is used in a service, update your service with the updated task definition. For deactivate previous task definition, Go back to Task Definitions and select the original task definition family. In the Task definition: revision tab, select the older revision(s). From the Actions menu, choose Deregister and click on Deregister button in the Deregister window.
