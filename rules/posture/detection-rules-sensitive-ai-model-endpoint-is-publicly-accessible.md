# Sensitive AI Model Endpoint Is Publicly Accessible
Sev: Low
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AZURE_OPEN_AI_DEPLOYMENT; VERTEX_AI_AIPLATFORM_MODEL
Clouds: AZURE; GCP
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1030 (T1030)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-ai-model-endpoint-is-publicly-accessible

## Description

The AI model endpoint, trained on sensitive data, has been identified as open to the world without any network restrictions. This misconfiguration poses a severe security risk, as it could allow unauthorized access to the endpoint, potentially leading to the exposure of sensitive data, model misuse, or exploitation. Implementing appropriate network controls and access restrictions is critical to safeguarding sensitive AI resources and preventing data leakage. This exposure enables a model hijacking attack. Model hijacking occurs when an attacker gains unauthorized access to a deployed AI model. This unauthorized access enables the attacker to manipulate the model's functionality, compromise its performance, or extract proprietary information, leading to intellectual property theft. If the compromised model is hosted on cloud infrastructure, this could also result in maliciously increased model usage, causing significant cost escalations in cloud service billing.

## Remediation

Manual steps: GCP Vertex AI Model - Delete the Vertex AI Endpoint: Navigate to the Vertex AI section in the Google Cloud Console. In the left navigation pane, click on Online prediction under the Deploy and use section. Select the endpoint {entity} to enter its details page. For each model under Deployed models, click on the three buttons and select Undeploy model from endpoint. Return to the online prediction page, tick the box next to the endpoint {entity}, and select Delete. Azure Open AI Deployment - Delete the Azure Open AI Deployment: Sign in to the Azure portal. Under the AI Foundry panel, navigate to Azure OpenAI. Select the deployment {entity}. Click Delete. Azure Open AI Deployment - Change the deployment settings to private: Sign in to the Azure portal. Under the AI Foundry panel, navigate to Azure OpenAI. Select the deployment {entity}. On the left panel, select Networking under Resource Management. Under Allow access from, select Disabled or Selected Networks and Private Endpoints and choose the relevant networks and IP ranges.
