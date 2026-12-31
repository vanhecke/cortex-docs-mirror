# AWS Step Function state machines logging disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_STEP_FUNCTIONS_STATE_MACHINE
Clouds: AWS
FID: 60000917
FType: AWS Step Function state machines logging disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-step-function-state-machines-logging-disabled

## Description

AWS Step Function state machines lacking logging integration pose a significant security risk. Disabling logging hinders monitoring and troubleshooting, increasing the likelihood of undetected errors and security breaches. Step Functions orchestrate workflows across distributed applications. Without CloudWatch Logs, identifying execution failures, security issues, or malicious activity within these workflows becomes significantly difficult. Attackers could exploit this lack of visibility to manipulate state machine execution, potentially leading to data breaches or service disruptions. The impact of this misconfiguration includes compromised application workflows, difficulty in incident response, and reduced operational visibility. Enabling logging provides crucial audit trails for security investigations and operational analysis, improving overall system reliability and security posture. Proactive monitoring enables quicker identification and remediation of issues. To mitigate this risk, ensure all Step Function state machines are configured to log their executions to CloudWatch Logs. Regularly review and audit the logging configuration of existing state machines.

## Remediation

Manual steps: AWS Step Functions State Machine - Manual remediation steps: To enable logging on the Step Function state machine, follow the below steps: Log into the AWS console and navigate to the Step Function dashboard On the state machine page, select the reported state machine Click on 'Edit' Select 'Config' to edit the configuration Under the 'Config' tab, under the 'Logging' section, set 'Log level' to 'ALL' Click on 'Save'.
