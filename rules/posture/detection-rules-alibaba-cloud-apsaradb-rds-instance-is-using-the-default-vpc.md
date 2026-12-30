# Alibaba Cloud ApsaraDB RDS instance is using the default VPC

ID: posture/detection-rules-alibaba-cloud-apsaradb-rds-instance-is-using-the-default-vpc
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

ApsaraDB RDS instances using the default VPC present a significant security risk. This misconfiguration exposes the database instance to a broader network than intended, increasing the attack surface. ApsaraDB RDS instances are cloud-based relational database services. The default VPC provides a basic network configuration, lacking granular control over network access. Using the default VPC exposes the database to all other resources within that VPC, increasing the risk of unauthorized access and data breaches. Attackers might exploit this to gain unauthorized access to sensitive data. The impact of this misconfiguration is significant data exposure and potential data loss. A compromised database can lead to severe financial and reputational damage. Employing a dedicated VPC for each RDS instance enables precise network segmentation and access control, minimizing the blast radius of any potential breach. To mitigate this, create a dedicated VPC for each ApsaraDB RDS instance. Configure network access controls within the VPC to restrict access only to trusted IP addresses and resources. Regularly review and update these access controls to maintain a strong security posture.

## Response

Manual steps: Alibaba ApsaraDB for RDS - Manual remediation steps: NOTE: The VPC switching process will interrupt the availability of your instance for 30 seconds. Make sure that your application is configured with automatic reconnection policies. Log in to Alibaba Cloud Portal Go to ApsaraDB for RDS In the left navigation pane, click on 'Instances' Click on the reported instance In the left navigation pane, click on 'Database Connection' In the 'Database Connection' section, click on 'Switch VSwitch' On the 'Switch VSwitch' popup window, Choose custom VPC and Virtual Switch instead of default VPC from the 'Switch To' dropdown list. Click on OK Read the Notes properly and make sure all necessary actions are taken and then Click on 'Switch'
