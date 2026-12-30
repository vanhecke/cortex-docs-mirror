# Create profile exceptions

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Investigate issues > Issue investigation actions > Create profile exceptions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/issue-investigation-actions/create-profile-exceptions
Products: cortex-xsiam
Summary: Create profile exceptions in Cortex XSIAM for relevant XDR agent issues.
For Cortex XDR agent related issues, you can create profile exceptions for Window processes, BTP, and JAVA deserialization issues directly from the **Issues** table in Cortex XSIAM.

1. Identify an **XDR Agent** issue which has a category of **Exploit**, right-click and select **Manage Issue** → **Create issue exception**.
2. Select an **Exception Scope**:
   * **Global:** Apply the exception across your organization.
   * **Profile:** Apply the exception to an existing profile or click and enter a **Profile Name** to create a new profile.
3. Click **Add** to add the scope.
4. (Optional) View your profile exceptions.
   1. Go to **Inventory → Endpoints → Policy Management** → **Profiles**.
   2. In the **Profiles** table, locate the OS in which you created your global or profile exception and right-click to view or edit the exception properties.
