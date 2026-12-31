# Azure Microsoft Defender for IoT Hub not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_DEVICES_IOT_HUB_RESOURCE
Clouds: AZURE
FID: 60000968
FType: Azure Microsoft Defender for IoT Hub not enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-iot-hub-not-enabled

## Description

Azure IoT Hubs lacking Microsoft Defender for IoT are susceptible to security breaches. This misconfiguration leaves IoT devices and the hub vulnerable to unauthorized access and data compromise. Microsoft Defender for IoT enhances the security of Azure IoT Hubs by providing continuous monitoring and threat detection. Its absence increases the risk of successful attacks exploiting vulnerabilities in IoT devices, potentially leading to data breaches, operational disruptions, and significant financial losses. Attackers could gain unauthorized access to sensitive data transmitted through the hub or compromise devices to launch further attacks. The impact of this misconfiguration includes data breaches, compromised IoT devices, and service disruptions. Enabling Microsoft Defender for IoT strengthens the security posture, providing proactive threat detection, reducing the attack surface, and mitigating the risk of significant security incidents. Early detection and response capabilities are crucial in minimizing the impact of such breaches. To remediate this, explicitly enable Microsoft Defender for IoT on all Azure IoT Hubs. Regularly review and update the security settings of the IoT Hubs. Ensure that all security alerts and recommendations from Defender for IoT are addressed promptly.

## Remediation

Manual steps: Azure Devices IoT Hub Resource - Manual remediation steps: To enable Microsoft Defender for IoT on Azure IoT Hub follow the below URL: https://learn.microsoft.com/en-us/azure/defender-for-iot/device-builders/quickstart-onboard-iot-hub#enable-defender-for-iot-on-an-existing-iot-hub
