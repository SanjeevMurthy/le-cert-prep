# AZ-104 Practice Questions

50 scenario-based practice questions organized by exam domain. Distribution mirrors exam weights:
- Domain 1 (Manage Azure Identities and Governance): 12 questions (20-25%)
- Domain 2 (Implement and Manage Storage): 9 questions (15-20%)
- Domain 3 (Deploy and Manage Azure Compute Resources): 12 questions (20-25%)
- Domain 4 (Implement and Manage Virtual Networking): 9 questions (15-20%)
- Domain 5 (Monitor and Maintain Azure Resources): 8 questions (10-15%)

All questions are multiple-choice (MCQ) or multi-select, matching the real exam format. Each includes a detailed explanation covering correct and incorrect options.

---

## Domain 1: Manage Azure Identities and Governance (20-25%)

### Q1. Microsoft Entra ID — User Assignment

**Difficulty:** Easy

Your organization has a Microsoft Entra ID tenant. A new employee named Alex Chen needs to be created as a member user with the User Principal Name `achen@contoso.com`. Alex should be forced to change their password at first sign-in.

Which PowerShell command accomplishes this?

A. `New-AzADUser -DisplayName "Alex Chen" -UserPrincipalName achen@contoso.com -Password (ConvertTo-SecureString "TempPass1!" -AsPlainText -Force) -ForceChangePasswordNextLogin`

B. `New-MgUser -DisplayName "Alex Chen" -UserPrincipalName achen@contoso.com -PasswordProfile @{Password="TempPass1!"; ForceChangePasswordNextSignIn=$true} -AccountEnabled -MailNickname "achen"`

C. `New-AzureADUser -DisplayName "Alex Chen" -UserPrincipalName achen@contoso.com -Password "TempPass1!" -ForceChangePasswordNextLogin $true`

D. `az ad user create --display-name "Alex Chen" --password "TempPass1!" --user-principal-name achen@contoso.com --force-change-password-next-login true`

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** `New-MgUser` is the current Microsoft Graph PowerShell cmdlet for creating users in Microsoft Entra ID. It uses the `-PasswordProfile` parameter as a hashtable containing both the password and the `ForceChangePasswordNextSignIn` property. The `-AccountEnabled` switch and `-MailNickname` are required parameters.

- **A is wrong.** `New-AzADUser` is from the Az PowerShell module and does support user creation, but the parameter `-ForceChangePasswordNextLogin` is not a valid parameter for this cmdlet. The Az module's `New-AzADUser` uses `-ForceChangePasswordNextSignIn` within a password profile object, not as a standalone switch.

- **C is wrong.** `New-AzureADUser` is from the deprecated AzureAD PowerShell module (now replaced by Microsoft Graph PowerShell). Even when it was current, it did not accept `-Password` as a plain string or `-ForceChangePasswordNextLogin` as a direct parameter — it required a `PasswordProfile` object.

- **D is wrong.** The Azure CLI command `az ad user create` does exist, but the parameter `--force-change-password-next-login` is not valid. The correct Azure CLI parameter is `--force-change-password-next-sign-in true`. The question asks specifically for a PowerShell command, and this is Azure CLI.

</details>

---

### Q2. RBAC — Scope Hierarchy

**Difficulty:** Medium

Your company has the following Azure hierarchy:

- Management Group: `Corp-MG`
  - Subscription: `Production-Sub`
    - Resource Group: `App-RG`
      - Resource: `webapp-prod` (App Service)

A security engineer is assigned the **Reader** role at the `Corp-MG` management group scope and the **Contributor** role at the `App-RG` resource group scope.

Which of the following statements is TRUE about the security engineer's effective permissions?

A. The engineer has Contributor access to `webapp-prod` and Reader access to everything else in `Production-Sub`, because Azure RBAC uses the most restrictive role when conflicts exist.

B. The engineer has Contributor access to all resources in `App-RG` and Reader access to all other resources under `Corp-MG`, because RBAC roles are additive.

C. The engineer has Reader access to `webapp-prod` because the Reader role at the management group scope overrides the Contributor role at the resource group scope.

D. The engineer has Contributor access to all resources in `Production-Sub` because a role at a lower scope overrides a role at a higher scope.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Azure RBAC is additive. When multiple role assignments apply to the same user, the effective permissions are the UNION of all permissions granted. The Reader role at `Corp-MG` flows down to everything beneath it (including `Production-Sub`, `App-RG`, and `webapp-prod`). The Contributor role at `App-RG` adds write permissions to resources within that resource group. The result: Contributor on `App-RG` resources, Reader on everything else.

- **A is wrong.** Azure RBAC does NOT use a "most restrictive" model. It is purely additive — permissions are unioned, not intersected. There is no concept of a more restrictive role "winning" over a less restrictive one (except for deny assignments, which are a separate mechanism).

- **C is wrong.** Higher-scope roles do NOT override lower-scope roles. RBAC inheritance flows downward (parent to child), and roles are additive. A Reader role at management group scope does not cancel out a Contributor role at a lower scope.

- **D is wrong.** The Contributor role at `App-RG` does NOT extend to all of `Production-Sub`. Roles are scoped — the Contributor role applies only to `App-RG` and its resources, not to sibling resource groups or the subscription as a whole.

</details>

---

### Q3. Azure Policy — Enforcement

**Difficulty:** Medium

Your organization applies an Azure Policy with the effect **Deny** at the subscription scope. The policy denies creation of virtual machines with the SKU `Standard_D2s_v3`. A developer tries to deploy a `Standard_D2s_v3` VM into a resource group within that subscription using an ARM template.

What happens?

A. The VM deployment succeeds because ARM template deployments bypass Azure Policy evaluation.

B. The VM deployment fails with a policy violation error during the resource provider validation stage.

C. The VM deployment succeeds but the VM is flagged as non-compliant in the Azure Policy compliance dashboard.

D. The VM deployment succeeds if the developer has the Owner role on the resource group, because Owner can override policy.

E. The VM deployment fails only if the policy assignment has an enforcement mode set to `DoNotEnforce`.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Azure Policy with a **Deny** effect blocks resource creation or modification that violates the policy rule. This evaluation occurs during the resource provider request processing, before the resource is actually created. The deployment fails with a `RequestDisallowedByPolicy` error regardless of the deployment method (portal, CLI, ARM template, Terraform, etc.).

- **A is wrong.** ARM template deployments do NOT bypass Azure Policy. Policy evaluation applies to ALL resource creation and modification requests that pass through Azure Resource Manager, including ARM templates, Bicep, Terraform, Azure CLI, PowerShell, and the portal.

- **C is wrong.** This describes the behavior of the **Audit** effect, not the **Deny** effect. With Audit, the resource is created but flagged as non-compliant. With Deny, creation is blocked entirely.

- **D is wrong.** The Owner role does NOT override Azure Policy. Azure Policy operates at the Azure Resource Manager level and is enforced regardless of the user's RBAC role. Even a subscription Owner cannot bypass a Deny policy. To allow the deployment, the policy assignment itself must be modified or removed (which requires `Microsoft.Authorization/policyAssignments/*` permissions).

- **E is wrong.** This is the opposite of correct. When enforcement mode is set to `DoNotEnforce`, the policy evaluates resources for compliance reporting but does NOT actually block deployments. If the enforcement mode is `DoNotEnforce`, the deployment would SUCCEED. The deployment fails when enforcement mode is the default (`Default`), meaning the policy is actively enforced.

</details>

---

### Q4. Management Groups — Hierarchy

**Difficulty:** Easy

You are designing the Azure management group hierarchy for a multinational corporation. The company requires that all subscriptions in the European region must enforce data residency policies, while North American subscriptions need different compliance policies.

Which approach correctly implements this?

A. Create two top-level management groups under the Tenant Root Group: `Europe-MG` and `NorthAmerica-MG`. Move the respective subscriptions under each management group. Apply Azure Policy at each management group for region-specific compliance.

B. Create Azure Policy assignments directly on each subscription with conditions to check the subscription's geographical metadata.

C. Create two custom RBAC roles — one for Europe and one for North America — and assign them at the subscription level to enforce data residency.

D. Create resource groups named `Europe` and `NorthAmerica` within a single subscription and apply policies at the resource group level.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: A**

**Explanation:**

- **A is correct.** Management groups are designed exactly for this purpose — organizing subscriptions into logical hierarchies and applying governance (Azure Policy, RBAC) at scale. By creating region-specific management groups under the Tenant Root Group and placing subscriptions under the appropriate management group, you can apply policies that automatically inherit down to all subscriptions and resources beneath them.

- **B is wrong.** While you can apply policies per-subscription, this does not scale. Subscriptions do not have "geographical metadata" as a built-in property. This approach also requires manually managing policy assignments on every individual subscription, which becomes error-prone as the organization grows.

- **C is wrong.** RBAC roles control WHO can do WHAT on Azure resources. They do not enforce data residency or compliance constraints on resource configurations. Data residency is enforced through Azure Policy (e.g., restricting allowed resource locations), not through RBAC.

- **D is wrong.** Resource groups are containers for resources within a single subscription — they are not a mechanism for segregating regional compliance requirements across an enterprise. A multinational corporation would typically use multiple subscriptions, not a single subscription with named resource groups.

</details>

---

### Q5. Self-Service Password Reset (SSPR)

**Difficulty:** Medium

You configure Microsoft Entra ID Self-Service Password Reset (SSPR) for your tenant. You set the number of authentication methods required to reset to **2** and enable the following methods: Mobile phone, Email, Security questions (5 questions required, 3 to reset).

A user registered only their mobile phone number and email address. The user attempts to reset their password.

What happens?

A. The user cannot reset their password because they have not registered security questions, which are mandatory when enabled.

B. The user can reset their password by verifying both their mobile phone and email address.

C. The user can reset their password by verifying only their mobile phone because it is the strongest authentication method.

D. The user is prompted to register security questions before the password reset can proceed.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** When SSPR requires 2 authentication methods, the user needs to verify ANY two of the enabled methods they have registered. Since the user registered both mobile phone and email, they satisfy the requirement and can reset by verifying both. Users are not required to register ALL available methods — only enough to meet the minimum number required.

- **A is wrong.** Security questions are not mandatory for all users just because they are enabled as an option. They are one of several available methods. As long as the user has registered at least the required number of methods (2 in this case), they can proceed.

- **C is wrong.** The user must verify the number of methods specified in the policy (2), not just one "strongest" method. SSPR does not have a concept of method strength overriding the required count. Both registered methods must be verified.

- **D is wrong.** SSPR does not interrupt the reset flow to force additional method registration. If the user has enough registered methods to meet the requirement, the reset proceeds. Registration enforcement happens during the combined registration experience at sign-in (if the registration policy requires it), not during the reset flow itself.

</details>

---

### Q6. Resource Locks

**Difficulty:** Easy

You place a **ReadOnly** resource lock on a resource group named `Production-RG`. The resource group contains an Azure SQL Database and a Storage Account.

Which of the following operations will SUCCEED? (Choose 2)

A. Reading data from a blob in the Storage Account

B. Adding a new tag to the resource group

C. Uploading a new blob to a container in the Storage Account

D. Deleting the Azure SQL Database

E. Creating a new virtual machine inside `Production-RG`

<details>
<summary><b>Answer</b></summary>

**Correct Answers: A, C**

**Explanation:**

- **A is correct.** Reading blob data is a data-plane operation. ReadOnly resource locks apply to management-plane operations (Azure Resource Manager operations), not data-plane operations. Reading data from storage is unaffected.

- **C is correct.** Uploading a blob is also a data-plane operation. Resource locks do not restrict data-plane operations like reading/writing blob data, querying a SQL database, or inserting table records. The lock prevents management operations on the resource itself (changing SKU, deleting), not operations on the data within the resource.

- **B is wrong.** Adding a tag is a management-plane operation that modifies the resource's metadata. A ReadOnly lock prevents all write and delete management operations on the resource group and its inherited resources. Modifying tags is blocked.

- **D is wrong.** Deleting a resource is a management-plane write/delete operation. A ReadOnly lock prevents both modifications and deletions. Even a Delete lock alone would block this — a ReadOnly lock is more restrictive than a Delete lock.

- **E is wrong.** Creating a new resource inside the resource group is a management-plane write operation. The ReadOnly lock inherited from the resource group prevents the creation of new resources within it.

</details>

---

### Q7. RBAC — Custom Roles

**Difficulty:** Hard

You need to create a custom RBAC role that allows users to restart virtual machines but NOT start, stop (deallocate), or delete them. The role should be assignable at the subscription scope for subscription `Sub-A`.

Which role definition JSON is correct?

A.
```json
{
  "Name": "VM Restart Operator",
  "Actions": ["Microsoft.Compute/virtualMachines/restart/action"],
  "NotActions": [],
  "AssignableScopes": ["/subscriptions/{Sub-A-id}"]
}
```

B.
```json
{
  "Name": "VM Restart Operator",
  "Actions": ["Microsoft.Compute/virtualMachines/*"],
  "NotActions": [
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/deallocate/action",
    "Microsoft.Compute/virtualMachines/delete"
  ],
  "AssignableScopes": ["/subscriptions/{Sub-A-id}"]
}
```

C.
```json
{
  "Name": "VM Restart Operator",
  "Actions": ["Microsoft.Compute/virtualMachines/restart/action",
              "Microsoft.Compute/virtualMachines/read"],
  "NotActions": [],
  "AssignableScopes": ["/subscriptions/{Sub-A-id}"]
}
```

D.
```json
{
  "Name": "VM Restart Operator",
  "Actions": ["Microsoft.Compute/virtualMachines/restart/action"],
  "NotActions": [
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/deallocate/action"
  ],
  "AssignableScopes": ["/"]
}
```

<details>
<summary><b>Answer</b></summary>

**Correct Answer: C**

**Explanation:**

- **C is correct.** To restart a VM, the user needs `Microsoft.Compute/virtualMachines/restart/action`. However, to actually find and select the VM (in the portal or via CLI), the user also needs `Microsoft.Compute/virtualMachines/read`. Without read access, the user cannot see the VM to restart it. This follows the principle of least privilege — only restart and read permissions are granted. `NotActions` is empty because we are explicitly listing only the actions needed rather than granting broad access and subtracting.

- **A is wrong.** While this grants the restart action, it omits `Microsoft.Compute/virtualMachines/read`. Without read permission, the user cannot list or view VMs, making the restart permission effectively useless. The user would get "resource not found" errors when trying to target a VM.

- **B is wrong.** This grants `Microsoft.Compute/virtualMachines/*` (ALL VM operations) and then uses `NotActions` to subtract start, deallocate, and delete. However, `NotActions` does NOT deny — it only subtracts from the `Actions` set. This role still grants many unintended permissions like `write` (modify VM), `powerOff/action` (force stop without deallocation), `redeploy/action`, `capture/action`, etc. This violates least privilege. Also, `delete` is expressed as an action operation (`Microsoft.Compute/virtualMachines/delete`), which is correct, but the overall approach is far too permissive.

- **D is wrong.** The `NotActions` are pointless here because `NotActions` subtracts from `Actions`. Since `Actions` only includes `restart/action`, there is nothing to subtract — the start and deallocate actions were never granted. Additionally, `AssignableScopes` is set to `"/"` (Tenant Root Group), but the requirement specifies it should be assignable only at subscription `Sub-A`. Setting assignable scope to the root requires Global Administrator privileges elevated to manage all Azure resources, which violates least privilege. Also, like option A, it lacks the read permission.

</details>

---

### Q8. Cost Management — Budgets and Alerts

**Difficulty:** Medium

Your finance team requires that an email notification be sent to the team distribution list when Azure spending in the `Development-Sub` subscription reaches 75% of the monthly budget of $10,000. They also want a second notification at 100% that triggers an Azure Automation runbook to shut down non-essential VMs.

What should you configure?

A. Create an Azure Monitor metric alert on the subscription's cost metric with two thresholds (75% and 100%) and configure an action group with email and webhook actions.

B. Create a budget in Azure Cost Management at the subscription scope with two alert conditions: one at 75% of actual cost with an email action group, and one at 100% of actual cost with an action group that includes email and an Automation runbook webhook.

C. Create two separate Azure Advisor alerts — one for cost at 75% and one at 100% — each configured with the appropriate notification actions.

D. Create a Logic App that queries the Cost Management API daily and sends emails or triggers runbooks based on the current spending percentage.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Azure Cost Management budgets are the native, purpose-built feature for tracking spending against a defined amount and triggering notifications at specified thresholds. A single budget can have multiple alert conditions at different percentages. Each alert condition can be configured with action groups that support email, SMS, webhooks (for Automation runbooks), and other notification types. You set the scope to the subscription and define alerts at 75% and 100% of the budgeted amount.

- **A is wrong.** Azure Monitor metric alerts are designed for resource-level operational metrics (CPU, memory, disk, etc.), not for subscription-level cost tracking. Cost data is not exposed as a standard Azure Monitor metric that you can alert on in this way. Cost Management has its own alerting mechanism through budgets.

- **C is wrong.** Azure Advisor provides recommendations (cost optimization, security, reliability, etc.), not customizable spending threshold alerts. Advisor may recommend cost savings, but it does not let you configure percentage-based budget alerts with custom actions.

- **D is wrong.** While this could technically work as a custom solution, it is unnecessarily complex and is not the recommended approach. Azure Cost Management budgets provide this functionality natively with built-in integration for email, action groups, and webhooks. Building a custom Logic App would require managing the Logic App resource, handling API authentication, parsing cost data, and maintaining the workflow — all for functionality that already exists out of the box.

</details>

---

### Q9. Microsoft Entra ID — Group Types

**Difficulty:** Medium

You need to create a group in Microsoft Entra ID that will be used to assign licenses to users. The group membership should be determined automatically based on the user's department attribute being set to "Engineering".

Which combination of group type and membership type should you use?

A. Security group with Assigned membership

B. Microsoft 365 group with Dynamic User membership

C. Security group with Dynamic User membership

D. Microsoft 365 group with Assigned membership

E. Security group with Dynamic Device membership

<details>
<summary><b>Answer</b></summary>

**Correct Answer: C**

**Explanation:**

- **C is correct.** A Security group with Dynamic User membership is the correct choice. Security groups can be used for license assignment in Microsoft Entra ID. Dynamic User membership allows you to define a rule (e.g., `user.department -eq "Engineering"`) that automatically adds and removes users based on their attributes. This meets both requirements: license assignment and automatic membership based on department.

- **A is wrong.** A Security group with Assigned membership does support license assignment, but membership would need to be manually managed. The requirement specifies that membership should be determined automatically based on the department attribute, which requires Dynamic User membership.

- **B is wrong.** Microsoft 365 groups with Dynamic User membership can automatically populate membership based on user attributes. However, Microsoft 365 groups are designed for collaboration scenarios (shared mailbox, SharePoint site, Teams). While they can technically be used for license assignment, Security groups are the recommended and more appropriate group type for license management.

- **D is wrong.** This has the same issue as option B (Microsoft 365 group is not ideal for license assignment) plus the same issue as option A (Assigned membership does not provide automatic membership based on attributes).

- **E is wrong.** Dynamic Device membership creates membership rules based on device attributes, not user attributes. Since the requirement is to base membership on the user's department attribute, Dynamic Device membership cannot evaluate user properties like `department`.

</details>

---

### Q10. Tags and Azure Policy — Inheritance

**Difficulty:** Hard

**Scenario:** Your company requires that all resources have a `CostCenter` tag. You need to implement a solution that:
1. Automatically inherits the `CostCenter` tag from the resource group to any new resources created within it (if the resource does not already have the tag).
2. Prevents creation of resource groups that do not have a `CostCenter` tag.

Which TWO Azure Policy definitions should you assign? (Choose 2)

A. A policy with effect **Deny** that denies creation of resource groups missing the `CostCenter` tag.

B. A policy with effect **Audit** that audits resources missing the `CostCenter` tag.

C. A policy with effect **Modify** that adds the `CostCenter` tag from the resource group to resources that are missing it.

D. A policy with effect **Append** that appends the `CostCenter` tag from the resource group to new resources.

E. A policy with effect **DeployIfNotExists** that deploys a remediation template to add the `CostCenter` tag to resources.

<details>
<summary><b>Answer</b></summary>

**Correct Answers: A, C**

**Explanation:**

- **A is correct.** A **Deny** policy targeting resource groups that are missing the `CostCenter` tag prevents the creation of non-compliant resource groups. This satisfies requirement #2. The policy rule would check `if type equals Microsoft.Resources/subscriptions/resourceGroups AND the CostCenter tag does not exist, then Deny`.

- **C is correct.** A **Modify** effect policy is the recommended approach for tag inheritance. The built-in policy "Inherit a tag from the resource group if missing" uses the Modify effect to automatically add the specified tag (and its value) from the parent resource group to newly created or updated resources that do not already have that tag. This satisfies requirement #1. The Modify effect requires a managed identity for remediation.

- **B is wrong.** The Audit effect only flags non-compliant resources in the compliance dashboard — it does not prevent creation or automatically add tags. This would identify resources without the tag but would not enforce or inherit anything.

- **D is wrong.** The **Append** effect can add fields to a resource during creation or update, but it has been largely superseded by **Modify** for tag scenarios. More importantly, Append cannot dynamically read the parent resource group's tag value and apply it to the child resource — it can only append static values defined in the policy rule. The Modify effect supports using `[resourceGroup().tags['CostCenter']]` to dynamically reference the parent resource group's tag value.

- **E is wrong.** **DeployIfNotExists** evaluates a resource and then deploys a separate ARM template if a condition is not met. While this could theoretically be used to add tags via a remediation deployment, it is overly complex for tag inheritance. The Modify effect is purpose-built for modifying resource properties like tags during the resource creation/update request itself, making it simpler and more immediate than a separate deployment.

</details>

---

### Q11. Subscriptions — Moving Resources

**Difficulty:** Hard

**Scenario:** Your company has two subscriptions: `Dev-Sub` and `Prod-Sub`, both under the same Microsoft Entra ID tenant. You need to move an Azure SQL Database server (with databases) from a resource group in `Dev-Sub` to a resource group in `Prod-Sub`.

Which of the following statements are TRUE? (Choose 2)

A. You must have write permissions on the source resource group in `Dev-Sub` and the destination resource group in `Prod-Sub`.

B. The move operation will cause downtime for the Azure SQL Database because resources are re-provisioned in the target subscription.

C. The resource ID of the Azure SQL Database server will change after the move.

D. All dependent resources (such as databases on the server) must be moved together with the SQL Server in the same move operation.

E. You can move the SQL Server to `Prod-Sub` while leaving its databases in `Dev-Sub`.

<details>
<summary><b>Answer</b></summary>

**Correct Answers: C, D**

**Explanation:**

- **C is correct.** When a resource is moved to a different resource group or subscription, its resource ID changes because the resource ID includes the subscription ID and resource group name in its path (e.g., `/subscriptions/{sub-id}/resourceGroups/{rg-name}/providers/Microsoft.Sql/servers/{server-name}`). Any references, scripts, or configurations using the old resource ID must be updated after the move.

- **D is correct.** Azure SQL Database servers and their databases are tightly coupled resources. When moving a SQL Server, ALL databases hosted on that server must be included in the same move operation. You cannot move a SQL Server without its databases or leave databases behind in the source subscription. This applies to both cross-resource-group and cross-subscription moves.

- **A is wrong (partially).** This is close but incomplete. You need `Microsoft.Resources/subscriptions/resourceGroups/moveResources/action` permission on the source resource group AND `Microsoft.Resources/subscriptions/resourceGroups/write` permission on the destination resource group. The requirement is specifically these move-related and write permissions, not generic "write permissions" on the resource group. More precisely, you also need read and write on the resource types being moved. The statement oversimplifies the permission requirements.

- **B is wrong.** Moving resources between subscriptions (within the same tenant) is a control-plane operation that changes the resource's metadata (resource ID, subscription association) but does NOT re-provision the underlying infrastructure. The SQL Database remains available during the move, though there may be a brief period where management operations are blocked. There is no data-plane downtime.

- **E is wrong.** As explained in option D, SQL Server and its databases must be moved together. The Azure Resource Manager will validate the move request and reject it if databases are not included with their parent server.

</details>

---

### Q12. Microsoft Entra ID — Conditional Access

**Difficulty:** Hard

**Scenario:** Your organization wants to enforce the following access requirements:
- All users accessing Azure portal must use multi-factor authentication (MFA)
- Users connecting from the corporate network (IP range 10.0.0.0/8) should be exempted from MFA
- Guest users should always be required to use MFA regardless of location

You create a Conditional Access policy with the following configuration:
- Users: All users
- Cloud apps: Microsoft Azure Management
- Conditions — Locations: Exclude named location "Corporate Network" (10.0.0.0/8)
- Grant: Require multi-factor authentication

What is the problem with this configuration?

A. The policy will not work because Azure portal is not the same as "Microsoft Azure Management" cloud app.

B. Guest users connecting from the corporate network will be exempted from MFA, violating the third requirement.

C. The IP range 10.0.0.0/8 is a private IP range and cannot be used as a named location because Azure sees the public IP of the NAT gateway, not the internal IP.

D. The policy will block all users who have not registered for MFA, including users on the corporate network.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** The policy excludes the "Corporate Network" location for ALL users, including guest users. Since guest users are part of "All users" and the location exclusion applies to all users in the policy, guest users connecting from the corporate network will NOT be prompted for MFA. This violates the third requirement that guest users should ALWAYS require MFA regardless of location. To fix this, you would need a second Conditional Access policy specifically targeting guest users with no location exclusion, or restructure the policies to handle the guest user scenario separately.

- **A is wrong.** "Microsoft Azure Management" is indeed the correct cloud app identifier for the Azure portal, Azure Resource Manager, Azure PowerShell, Azure CLI, and related management interfaces. This is the correct way to target Azure portal access in a Conditional Access policy.

- **C is wrong.** While 10.0.0.0/8 is an RFC 1918 private IP range, this is actually a valid concern in practice — but the question is about the policy configuration logic, not network routing. Named locations in Conditional Access do use the public IP address seen by Azure AD (the NAT/egress IP). In a real scenario, you would configure the corporate network's public egress IP. The question uses 10.0.0.0/8 to represent the corporate network conceptually, and the configuration issue is about the policy logic, not the IP range itself. Regardless, this is not the PRIMARY problem with the configuration.

- **D is wrong.** Conditional Access policies with "Require MFA" grant controls do not block users who have not registered for MFA. Instead, users who have not registered are redirected to the MFA registration flow (combined security information registration) when the policy triggers. They can complete registration and then satisfy the MFA requirement.

</details>

---

## Domain 2: Implement and Manage Storage (15-20%)

### Q13. Storage Account — Redundancy

**Difficulty:** Easy

Your company hosts a critical application whose data must survive a complete Azure region failure. The data must be readable from the secondary region at all times, even when the primary region is healthy.

Which storage redundancy option should you choose?

A. Zone-Redundant Storage (ZRS)

B. Geo-Redundant Storage (GRS)

C. Read-Access Geo-Redundant Storage (RA-GRS)

D. Locally Redundant Storage (LRS)

E. Geo-Zone-Redundant Storage (GZRS)

<details>
<summary><b>Answer</b></summary>

**Correct Answer: C**

**Explanation:**

- **C is correct.** Read-Access Geo-Redundant Storage (RA-GRS) replicates data to a secondary region (like GRS) AND provides read access to the secondary region at all times, without waiting for Microsoft to initiate a failover. The secondary endpoint is accessible via `{account-name}-secondary.blob.core.windows.net`. This meets both requirements: surviving a region failure and providing constant read access to the secondary.

- **A is wrong.** ZRS replicates data across three availability zones within a SINGLE region. It protects against zone-level failures but NOT region-level failures. If the entire region goes down, data is unavailable.

- **B is wrong.** GRS replicates data to a secondary region, so it survives region failures. However, the secondary region data is NOT readable unless Microsoft initiates a failover (or you initiate an account failover). The requirement states data must be readable from the secondary "at all times," which GRS does not provide.

- **D is wrong.** LRS maintains three copies of data within a single datacenter in a single region. It does not protect against zone or region failures.

- **E is wrong.** GZRS combines the benefits of ZRS (cross-zone replication in the primary region) with geo-replication to a secondary region. However, like GRS, the secondary region is NOT readable unless a failover occurs. You would need RA-GZRS (Read-Access Geo-Zone-Redundant Storage) for read access to the secondary. The question does not list RA-GZRS as an option, and GZRS alone does not meet the "readable at all times" requirement.

</details>

---

### Q14. Blob Storage — Access Tiers and Lifecycle Management

**Difficulty:** Medium

**Scenario:** Your company stores security camera footage as blobs in Azure Blob Storage. The footage is accessed frequently for the first 7 days, occasionally for the next 23 days, rarely for the next 335 days, and must be retained for 5 years for compliance but is never accessed after the first year.

Which lifecycle management policy best optimizes cost?

A. Store in Hot tier → Move to Cool after 7 days → Move to Cold after 30 days → Move to Archive after 365 days

B. Store in Hot tier → Move to Cool after 30 days → Move to Archive after 365 days

C. Store in Cool tier from the start → Move to Archive after 30 days

D. Store in Hot tier → Move to Archive after 7 days

<details>
<summary><b>Answer</b></summary>

**Correct Answer: A**

**Explanation:**

- **A is correct.** This policy aligns with the access pattern described:
  - **Hot tier (days 0-7):** Lowest access cost for frequently accessed data. Storage cost is higher but access is free/cheap.
  - **Cool tier (days 7-30):** Lower storage cost than Hot, with slightly higher access costs. Appropriate for "occasional" access. Minimum 30-day requirement is met since data stays from day 7 to day 30.
  - **Cold tier (days 30-365):** Even lower storage costs than Cool, appropriate for "rarely" accessed data. The Cold tier has a 90-day minimum storage duration and higher access costs, which is acceptable since data is rarely accessed.
  - **Archive tier (after 365 days):** Lowest storage cost, designed for data that is retained for compliance but almost never accessed. Archive has high access costs and retrieval latency (hours), which is acceptable since the data is never accessed after year one.

- **B is wrong.** This skips the Cold tier entirely, keeping data in Cool from day 7 to day 365. The Cool tier is more expensive for storage than the Cold tier. Since data is "rarely" accessed between days 30-365, moving to Cold at day 30 (as in option A) would save on storage costs during that 11-month period.

- **C is wrong.** Storing in the Cool tier from day one means paying higher access costs during the first 7 days when the data is accessed frequently. The Hot tier has much lower per-transaction costs, making it more cost-effective for frequently accessed data. Also, moving to Archive after only 30 days means that data accessed "rarely" between days 30-365 would require expensive and slow rehydration from Archive.

- **D is wrong.** Moving to Archive after only 7 days means any access during the "occasional" period (days 7-30) and "rare" period (days 30-365) would require rehydrating from Archive, which is extremely expensive and slow (up to 15 hours for standard rehydration). This would be far more costly than using Cool/Cold tiers for data that is still occasionally accessed.

</details>

---

### Q15. SAS Tokens — Types and Security

**Difficulty:** Medium

A developer generates an Account SAS token for a storage account and shares it with an external partner. Three days later, security discovers that the partner has been exfiltrating data.

You need to immediately revoke access without affecting other applications using the same storage account.

What should you do?

A. Regenerate the storage account access key that was used to sign the SAS token.

B. Delete the SAS token from the Azure portal.

C. Set the SAS token expiry time to a past date.

D. Change the storage account's network rules to deny the partner's IP address.

E. Rotate the Microsoft Entra ID tenant signing keys.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: A**

**Explanation:**

- **A is correct.** An Account SAS (and Service SAS without a stored access policy) is signed with the storage account access key. The only way to immediately revoke a SAS token that was generated directly with an access key is to regenerate that access key. Once the key is regenerated, the SAS token becomes invalid because its signature no longer matches a valid key. **However, this will also invalidate all other SAS tokens signed with the same key and may impact other applications.** The question says "without affecting other applications" — in practice, if other apps use the same key, they would be affected. This is a known limitation of Account SAS and is precisely why stored access policies (for Service SAS) or User Delegation SAS are recommended for revocability. Among the given options, this is still the correct answer as it is the only method that actually revokes the SAS.

- **B is wrong.** SAS tokens are not stored objects in the Azure portal — they are cryptographic strings generated client-side. There is no "delete" operation for a SAS token in the portal. Once generated, the token exists only as a string known to whoever has it.

- **C is wrong.** The SAS token's expiry is embedded in the token string and signed cryptographically. You cannot modify the expiry of an already-generated SAS token. The parameters (including expiry) are part of the signed content, and changing them would invalidate the signature. You would need to generate a new token, but the old token would still be valid until its original expiry.

- **D is wrong.** While adding network rules to deny the partner's IP address would block their access from that specific IP, this is not a reliable revocation method. The partner could use a VPN, different network, or other IP addresses to continue accessing the storage account with the still-valid SAS token. This is an access control workaround, not a revocation.

- **E is wrong.** Microsoft Entra ID tenant signing keys are used for User Delegation SAS tokens (signed with Entra ID credentials), not Account SAS tokens. Account SAS tokens are signed with storage account access keys, which are unrelated to Entra ID signing keys.

</details>

---

### Q16. Azure Files — Identity-Based Access

**Difficulty:** Hard

**Scenario:** Your organization wants to migrate on-premises file shares to Azure Files. The requirements are:
- Users must authenticate with their Active Directory credentials
- NTFS permissions must be preserved
- The file share must be accessible via SMB from Windows 10 workstations joined to the on-premises Active Directory domain
- The on-premises Active Directory is synchronized with Microsoft Entra ID via Microsoft Entra Connect

Which steps are required? (Choose 2)

A. Enable Microsoft Entra Domain Services (Azure AD DS) for the tenant and join the storage account to the managed domain.

B. Enable on-premises Active Directory Domain Services (AD DS) authentication on the storage account by registering the storage account as a computer account in your on-premises AD.

C. Assign Azure RBAC roles (such as Storage File Data SMB Share Contributor) to users at the file share level and configure NTFS permissions using `icacls` after mounting the share with the storage account key.

D. Configure Azure Files to use anonymous access and rely solely on NTFS permissions for access control.

E. Create a VPN or ExpressRoute connection and configure the share to use NFS protocol instead of SMB.

<details>
<summary><b>Answer</b></summary>

**Correct Answers: B, C**

**Explanation:**

- **B is correct.** To use on-premises AD DS credentials with Azure Files over SMB, you must enable on-premises AD DS authentication on the storage account. This involves registering the storage account as a computer account (or service logon account) in your on-premises Active Directory domain, which allows Kerberos authentication tickets to be issued for the Azure Files endpoint. Since the organization already has on-premises AD synchronized with Entra ID, this is the appropriate identity source.

- **C is correct.** Azure Files identity-based access works in two layers: (1) share-level permissions controlled by Azure RBAC (e.g., `Storage File Data SMB Share Contributor`, `Storage File Data SMB Share Reader`), and (2) directory/file-level permissions using NTFS ACLs. To configure NTFS permissions, you first mount the share using the storage account key (superuser access), then use `icacls` or Windows File Explorer to set the granular NTFS permissions. Both layers must be configured.

- **A is wrong.** Microsoft Entra Domain Services (Azure AD DS) is a managed domain service in Azure. While it IS a supported identity source for Azure Files, the scenario specifies that the organization uses on-premises AD DS (not Azure AD DS) and that workstations are joined to the on-premises domain. Using Azure AD DS would require workstations to be joined to the Azure AD DS managed domain instead, which does not match the existing infrastructure.

- **D is wrong.** Azure Files does not support anonymous access for SMB shares. Authentication is mandatory for SMB access. Even if it were possible, relying on NTFS permissions alone without proper identity-based authentication would be a security risk and would not meet the requirement of using AD credentials.

- **E is wrong.** The requirement specifies SMB access from Windows 10 workstations, not NFS. While Azure Files supports NFS, it is primarily for Linux clients. Additionally, while network connectivity (VPN/ExpressRoute) may be needed for private endpoint access, switching to NFS would not satisfy the requirement for AD credential authentication via SMB.

</details>

---

### Q17. AzCopy — Data Transfer

**Difficulty:** Easy

You need to copy all blobs from a container named `source-data` in storage account `storageA` to a container named `backup-data` in storage account `storageB`. Both storage accounts use Microsoft Entra ID authentication.

Which AzCopy command is correct?

A. `azcopy copy "https://storageA.blob.core.windows.net/source-data/*" "https://storageB.blob.core.windows.net/backup-data" --recursive`

B. `azcopy sync "https://storageA.blob.core.windows.net/source-data" "https://storageB.blob.core.windows.net/backup-data" --delete-destination=true`

C. `azcopy copy "https://storageA.blob.core.windows.net/source-data" "https://storageB.blob.core.windows.net/backup-data" --recursive`

D. `azcopy move "https://storageA.blob.core.windows.net/source-data/*" "https://storageB.blob.core.windows.net/backup-data" --recursive`

<details>
<summary><b>Answer</b></summary>

**Correct Answer: C**

**Explanation:**

- **C is correct.** `azcopy copy` with the `--recursive` flag copies all blobs from the source container to the destination container, preserving the directory structure. When you specify the container URL without a wildcard, AzCopy with `--recursive` copies all contents. Since both accounts use Entra ID authentication, you would first run `azcopy login` to authenticate. The server-to-server copy between storage accounts uses the Azure backbone network.

- **A is wrong.** Using `/*` as a wildcard in the source URL is a valid pattern for AzCopy in some cases, but when combined with `--recursive`, specifying the container URL directly (without the wildcard) is the standard and recommended syntax. More importantly, when using a wildcard with Entra ID authentication (OAuth), AzCopy may have issues because OAuth does not support wildcard patterns in the same way SAS tokens do. The container-level URL in option C is more reliable.

- **B is wrong.** `azcopy sync` synchronizes the destination with the source, which can include deleting blobs in the destination that do not exist in the source (when `--delete-destination=true`). The requirement is to copy blobs for backup, not synchronize. Using sync with `--delete-destination=true` is destructive and could delete existing data in the destination container.

- **D is wrong.** `azcopy move` is not a valid AzCopy command for cross-storage-account operations between different accounts. AzCopy does not support direct move operations between storage accounts. A "move" would require a copy followed by a delete from the source, which `azcopy copy` followed by a manual delete would accomplish. The requirement is to copy, not move.

</details>

---

### Q18. Storage Firewalls and Virtual Networks

**Difficulty:** Medium

You have a storage account with the firewall configured to "Enabled from selected virtual networks and IP addresses." You add VNet `Prod-VNet` with subnet `App-Subnet` to the allowed list. A VM in `App-Subnet` can access the storage account, but a developer's laptop on the corporate network (public IP 203.0.113.50) cannot.

What should you do to allow the developer access while maintaining security?

A. Add the IP address 203.0.113.50 to the storage account firewall rules.

B. Disable the storage account firewall entirely.

C. Add a service endpoint for Microsoft.Storage on the corporate network.

D. Create a private endpoint for the storage account in the corporate network.

E. Change the firewall setting to "Enabled from all networks."

<details>
<summary><b>Answer</b></summary>

**Correct Answer: A**

**Explanation:**

- **A is correct.** The storage account firewall supports adding specific public IP addresses or CIDR ranges to the allow list. Adding the developer's corporate network public IP (203.0.113.50) grants access from that IP while maintaining the firewall for all other traffic. This is the simplest and most appropriate solution for allowing a specific external IP.

- **B is wrong.** Disabling the firewall would allow access from ALL networks, which violates the requirement to "maintain security." The firewall was enabled for a reason, and removing it exposes the storage account to the entire internet.

- **C is wrong.** Service endpoints are configured on Azure VNet subnets, not on corporate/on-premises networks. You cannot add a service endpoint on a non-Azure network. Service endpoints work by adding an optimized route from an Azure subnet to the Azure service, which is not applicable to external corporate networks.

- **D is wrong.** A private endpoint creates a private IP address in an Azure VNet for the storage account. While this is a valid approach for Azure-connected networks, the developer's laptop is on a corporate network. Unless the corporate network has VPN/ExpressRoute connectivity to the Azure VNet where the private endpoint resides, a private endpoint alone would not resolve the connectivity issue. The question does not mention VPN/ExpressRoute connectivity, and this approach is significantly more complex than simply adding an IP rule.

- **E is wrong.** This is equivalent to disabling the firewall — it allows access from all networks, which does not maintain security.

</details>

---

### Q19. Blob Soft Delete and Versioning

**Difficulty:** Medium

You have blob soft delete enabled with a 14-day retention period and blob versioning enabled on a storage account. A developer accidentally deletes a blob named `report.csv` and then realizes the mistake 10 days later.

How can the blob be recovered?

A. Use the Azure portal to navigate to the container, enable "Show deleted blobs," select the soft-deleted blob, and click "Undelete."

B. Restore the blob from the storage account's automatic backup, which is created every 24 hours.

C. The blob cannot be recovered because blob versioning and soft delete are mutually exclusive features.

D. Contact Microsoft Support to restore the blob from Azure's internal backup systems.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: A**

**Explanation:**

- **A is correct.** When blob soft delete is enabled, deleted blobs are retained in a soft-deleted state for the configured retention period (14 days in this case). Since only 10 days have passed, the blob is still within the retention window. In the Azure portal, you can show deleted blobs, select the soft-deleted blob, and undelete it. Alternatively, you can use Azure CLI: `az storage blob undelete --container-name <container> --name report.csv --account-name <account>`.

- **B is wrong.** Azure Storage does not automatically create backups every 24 hours. There is a point-in-time restore feature for blob storage (currently in preview/GA depending on the region and account type), but it requires that both blob soft delete, versioning, and change feed are enabled. The question asks about recovery via soft delete, which is the direct and correct method. There is no automatic "24-hour backup" feature as described.

- **C is wrong.** Blob versioning and soft delete are NOT mutually exclusive — they are complementary features that can be enabled simultaneously. Versioning creates a new version for every overwrite, while soft delete retains deleted blobs and versions. Together, they provide comprehensive data protection.

- **D is wrong.** You do not need to contact Microsoft Support to recover a soft-deleted blob. Soft delete is a self-service feature that you manage through the portal, CLI, PowerShell, or REST API. Microsoft Support does not restore blobs from internal backup systems — if soft delete is not enabled and the retention period has passed, the data is permanently gone.

</details>

---

### Q20. Stored Access Policies

**Difficulty:** Hard

You create a stored access policy on a blob container named `logs` with the following properties:
- Identifier: `log-policy`
- Start time: 2026-01-01T00:00:00Z
- Expiry time: 2026-12-31T23:59:59Z
- Permissions: Read, List

You then generate a Service SAS token referencing this stored access policy. Two months later, you need to revoke access for a specific user who has the SAS token, but other users also have SAS tokens referencing the same stored access policy.

What is the BEST approach?

A. Modify the stored access policy to change the expiry time to the current date and time, then create a new stored access policy with a new identifier for the other users to generate new SAS tokens.

B. Delete the stored access policy, which will immediately invalidate ALL SAS tokens referencing it, then create a new policy for the remaining authorized users.

C. Regenerate the storage account access key, which will invalidate all SAS tokens.

D. Change the permissions on the stored access policy from Read, List to none.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Deleting the stored access policy immediately invalidates ALL SAS tokens that reference it. Since you cannot revoke individual SAS tokens (they are self-contained cryptographic strings), the approach is to invalidate the policy and then create a new one for authorized users. The remaining users can generate new SAS tokens from the new policy. While this temporarily disrupts other users, it is the cleanest and most immediate revocation method for SAS tokens linked to a stored access policy.

- **A is wrong.** Modifying the stored access policy to expire immediately would indeed invalidate all current SAS tokens, but it is functionally equivalent to deleting the policy with extra steps. More importantly, the key issue is that changing the expiry to "now" would affect all users equally — you still cannot selectively revoke a single user's token. However, this approach is less clean than deleting and recreating, and the question asks for the BEST approach.

- **C is wrong.** Regenerating the storage account access key would invalidate ALL SAS tokens across the ENTIRE storage account (not just those for the `logs` container), including Account SAS tokens, Service SAS tokens signed with that key, and tokens for other containers. This is a nuclear option that impacts far more than necessary and would disrupt all applications using any SAS token signed with that key.

- **D is wrong.** Changing permissions to "none" on the stored access policy would effectively make all referencing SAS tokens useless (no permissions = no operations allowed). However, this approach is ambiguous and less explicit than deleting the policy. It leaves a policy with no permissions, which is confusing for future administrators. Deleting and recreating is a cleaner, more intentional approach.

</details>

---

### Q21. Storage Account — Encryption

**Difficulty:** Easy

Which of the following statements about Azure Storage encryption is TRUE?

A. Azure Storage encryption must be explicitly enabled on each storage account after creation.

B. Azure Storage encryption is enabled by default for all storage accounts and uses Microsoft-managed keys, but you can optionally use customer-managed keys stored in Azure Key Vault.

C. Azure Storage encryption only encrypts blob data; Table, Queue, and File data are not encrypted.

D. Customer-managed keys (CMK) for Azure Storage encryption can be stored in any third-party key management system.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Azure Storage encryption (also called Storage Service Encryption or SSE) is automatically enabled for ALL storage accounts and cannot be disabled. By default, it uses 256-bit AES encryption with Microsoft-managed keys. You can optionally configure customer-managed keys (CMK) stored in Azure Key Vault or Azure Key Vault Managed HSM for additional control over the encryption keys.

- **A is wrong.** Azure Storage encryption is enabled by default and cannot be disabled. You do not need to (and cannot) explicitly enable it — it is always on for every storage account.

- **C is wrong.** Azure Storage encryption encrypts ALL storage services: Blobs, Files, Tables, and Queues. All data written to Azure Storage is automatically encrypted at rest, regardless of the storage service used.

- **D is wrong.** Customer-managed keys for Azure Storage must be stored in Azure Key Vault or Azure Key Vault Managed HSM. You cannot use arbitrary third-party key management systems directly. While Azure does support Bring Your Own Key (BYOK) to import keys into Key Vault from an on-premises HSM, the keys must reside in Azure Key Vault for the storage encryption integration.

</details>

---

## Domain 3: Deploy and Manage Azure Compute Resources (20-25%)

### Q22. ARM Templates — Deployment Modes

**Difficulty:** Medium

You have an ARM template that defines two resources: a Virtual Network and a Network Security Group. The target resource group `Networking-RG` already contains a Virtual Network, a Network Security Group, and a Load Balancer that were deployed previously.

You deploy the ARM template using **complete** mode.

What is the resulting state of `Networking-RG` after the deployment?

A. The resource group contains the Virtual Network, NSG, and Load Balancer (all three resources unchanged).

B. The resource group contains only the Virtual Network and NSG (the Load Balancer is deleted).

C. The deployment fails because the resource group already contains resources not defined in the template.

D. The resource group contains two Virtual Networks, two NSGs, and the Load Balancer.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** In **Complete** deployment mode, Azure Resource Manager deletes resources that exist in the resource group but are NOT defined in the template. Since the template defines only a Virtual Network and an NSG, the Load Balancer (which is not in the template) is deleted. The Virtual Network and NSG are updated to match the template definition. This is why complete mode should be used with extreme caution — it can unintentionally delete resources.

- **A is wrong.** This describes **Incremental** deployment mode behavior, not Complete mode. In Incremental mode, resources in the resource group that are not in the template are left unchanged. In Complete mode, they are deleted.

- **C is wrong.** The deployment does NOT fail. Complete mode is designed to make the resource group match the template exactly. It succeeds by deleting resources not in the template and creating/updating resources that are in the template.

- **D is wrong.** ARM template deployments do not create duplicate resources. If a resource with the same name and type already exists, it is updated to match the template's definition. Resources are identified by their name and type, not duplicated.

</details>

---

### Q23. Virtual Machine — Availability

**Difficulty:** Easy

You need to deploy a highly available web application across multiple VMs in a single Azure region. The application must be protected against both individual hardware failures and datacenter-level failures within the region.

Which availability option should you use?

A. Availability Set with 3 fault domains and 5 update domains

B. A single VM with a Premium SSD disk (which provides a 99.9% SLA)

C. Availability Zone deployment with VMs spread across 3 zones

D. Virtual Machine Scale Set in a single zone with 3 instances

<details>
<summary><b>Answer</b></summary>

**Correct Answer: C**

**Explanation:**

- **C is correct.** Availability Zones are physically separate datacenters within an Azure region, each with independent power, cooling, and networking. Deploying VMs across multiple Availability Zones protects against both individual hardware failures and datacenter-level failures (such as power outages or cooling failures affecting an entire datacenter). This provides a 99.99% SLA for VMs.

- **A is wrong.** Availability Sets distribute VMs across fault domains (separate racks with independent power/network) and update domains (logical groupings for planned maintenance). While this protects against individual hardware failures and planned maintenance, all VMs in an Availability Set are in the SAME datacenter. It does NOT protect against datacenter-level failures. The SLA for Availability Sets is 99.95%.

- **B is wrong.** A single VM cannot be "highly available" by definition. While a single VM with Premium SSD does provide a 99.9% SLA, this is a single point of failure — if the VM fails, the application is unavailable. High availability requires multiple VMs.

- **D is wrong.** A VM Scale Set in a SINGLE zone provides auto-scaling and load distribution within one availability zone (datacenter). It does not protect against datacenter-level failures. To protect against datacenter failures, the VMSS should be deployed across multiple zones (zone-spanning VMSS).

</details>

---

### Q24. VM Disks — Encryption

**Difficulty:** Medium

Your security team requires that all VM disks (OS and data) in the `Secure-RG` resource group be encrypted with customer-managed keys stored in Azure Key Vault. The Key Vault is in the same region as the VMs.

Which sequence of steps is correct?

A. Create an Azure Key Vault → Generate a key → Create a Disk Encryption Set referencing the key → Assign the Disk Encryption Set's managed identity Key Vault Crypto Service Encryption User permissions on the Key Vault → Create VMs with disks referencing the Disk Encryption Set

B. Create an Azure Key Vault → Generate a key → Enable Azure Disk Encryption (ADE) on each VM using the `Set-AzVMDiskEncryptionExtension` cmdlet → Point the extension to the Key Vault key

C. Create an Azure Key Vault → Enable disk encryption directly on the storage account underlying the managed disks → Associate the key with the VMs

D. Enable Microsoft Defender for Cloud's disk encryption recommendation → Defender automatically encrypts all disks using the Key Vault

<details>
<summary><b>Answer</b></summary>

**Correct Answer: A**

**Explanation:**

- **A is correct.** Server-Side Encryption (SSE) with customer-managed keys (CMK) for Azure Managed Disks uses a Disk Encryption Set. The correct workflow is: (1) Create a Key Vault with soft delete and purge protection enabled, (2) Create or import a key, (3) Create a Disk Encryption Set that references the Key Vault and key, (4) Grant the Disk Encryption Set's system-assigned managed identity the appropriate Key Vault permissions (Key Vault Crypto Service Encryption User role for RBAC, or Get/WrapKey/UnwrapKey for access policies), (5) Create or update VMs/disks to use the Disk Encryption Set for encryption.

- **B is wrong.** Azure Disk Encryption (ADE) using the VM extension (`Set-AzVMDiskEncryptionExtension`) is a different encryption approach that uses BitLocker (Windows) or DM-Crypt (Linux) within the guest OS. While ADE also uses Key Vault, it encrypts disks at the OS level, not at the platform/storage level. The question describes server-side encryption with CMK using a Disk Encryption Set, which is the recommended approach for CMK encryption of managed disks. ADE and SSE with CMK are different features.

- **C is wrong.** Azure Managed Disks do not have a user-accessible "underlying storage account" that you can configure. Managed disks abstract away the storage account. You cannot enable disk encryption by modifying a storage account setting. Encryption for managed disks is configured through Disk Encryption Sets or ADE, not through storage account encryption settings.

- **D is wrong.** Microsoft Defender for Cloud can identify unencrypted disks and generate recommendations, but it does NOT automatically encrypt disks. It provides recommendations and can be configured to trigger remediation through Azure Policy, but the actual encryption must be configured manually or through policy-driven automation, not by Defender directly.

</details>

---

### Q25. Virtual Machine Scale Sets — Scaling Policies

**Difficulty:** Medium

You have a Virtual Machine Scale Set running a web application behind an Azure Load Balancer. The VMSS is configured with:
- Minimum instances: 2
- Maximum instances: 10
- Scale-out rule: Add 2 instances when average CPU > 70% for 5 minutes
- Scale-in rule: Remove 1 instance when average CPU < 30% for 10 minutes
- Cool-down period: 5 minutes

At 10:00 AM, the VMSS has 2 instances and the average CPU jumps to 85%. What is the instance count at 10:15 AM, assuming CPU remains at 85%?

A. 2 instances

B. 4 instances

C. 6 instances

D. 8 instances

E. 10 instances

<details>
<summary><b>Answer</b></summary>

**Correct Answer: C**

**Explanation:**

- **C is correct.** Here is the timeline:
  - **10:00 AM:** CPU jumps to 85%. The scale-out rule requires CPU > 70% for 5 minutes.
  - **10:05 AM:** CPU has been > 70% for 5 minutes. Scale-out triggers: 2 instances added (2 → 4). Cool-down period starts (5 minutes).
  - **10:05 - 10:10 AM:** Cool-down period. No scaling actions occur even though CPU is still 85%.
  - **10:10 AM:** Cool-down ends. The rule evaluation restarts. CPU has been > 70%.
  - **10:15 AM:** CPU has been > 70% for 5 minutes since cool-down ended. Scale-out triggers again: 2 instances added (4 → 6). At 10:15 AM, the count is 6.

- **A is wrong.** The scale-out condition (CPU > 70% for 5 minutes) is met by 10:05 AM, so the VMSS would not remain at 2 instances.

- **B is wrong.** 4 instances would be the count at approximately 10:05 AM after the first scale-out. But since CPU remains at 85% and there is time for a second scale-out cycle (5-minute cool-down + 5-minute evaluation), a second scale-out occurs by 10:15 AM.

- **D is wrong.** 8 instances would require a third scale-out cycle, which would not complete by 10:15 AM. The third cycle would start evaluation at 10:15 AM and trigger at 10:20 AM (5-minute cool-down + 5-minute evaluation after the second scale-out at 10:15).

- **E is wrong.** 10 instances (the maximum) would require four scale-out cycles, which is not possible within 15 minutes given the cool-down and evaluation periods.

</details>

---

### Q26. Azure Container Instances — Deployment

**Difficulty:** Easy

You need to quickly deploy a single containerized application that runs a nightly data processing job. The job runs for approximately 30 minutes and then exits. You want to minimize cost and management overhead.

Which compute service should you use?

A. Azure Kubernetes Service (AKS) with a CronJob

B. Azure Container Instances (ACI) with a restart policy of "Never"

C. Azure App Service with an Always On setting enabled

D. Azure Virtual Machine with Docker installed and a scheduled task

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Azure Container Instances is the ideal service for short-lived, event-driven, or batch container workloads. ACI provides serverless container execution with per-second billing, meaning you only pay for the ~30 minutes the job runs. Setting the restart policy to "Never" ensures the container does not restart after the job completes. You can trigger the nightly run using Azure Logic Apps, Azure Automation, or an Azure Function on a timer.

- **A is wrong.** AKS is a full-featured container orchestration platform that requires managing a cluster (node pools, networking, upgrades). For a single nightly job, AKS introduces unnecessary complexity and ongoing cost (the cluster nodes run 24/7 even when no jobs are executing). AKS is designed for complex, multi-container applications that require orchestration, not for simple batch jobs.

- **C is wrong.** Azure App Service is designed for long-running web applications and APIs, not batch jobs that run and exit. The "Always On" setting keeps the app warm to prevent cold starts for web traffic — this is the opposite of what a batch job needs. App Service plans are billed continuously regardless of whether the app is processing requests.

- **D is wrong.** Running a VM with Docker requires managing the VM (patching, monitoring, security), and the VM runs 24/7 (or requires automation to start/stop). This has the highest management overhead and cost among the options. For a 30-minute nightly job, paying for a VM 24/7 is wasteful.

</details>

---

### Q27. App Service — Deployment Slots

**Difficulty:** Medium

You have an Azure App Service running a production web application in the `production` slot. You create a deployment slot named `staging`, deploy a new version of the application to `staging`, and verify it works correctly.

You perform a **swap** operation between `staging` and `production`.

Which of the following statements is TRUE after the swap?

A. The `staging` slot now contains the new version of the application, and the `production` slot contains the old version.

B. The `production` slot now contains the new version, and the `staging` slot contains the old version. Settings marked as "slot settings" are swapped along with the application code.

C. The `production` slot now contains the new version, and the `staging` slot contains the old version. Settings marked as "slot settings" remain with their respective slots and are NOT swapped.

D. Both slots now contain the new version of the application.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: C**

**Explanation:**

- **C is correct.** A swap operation exchanges the content (application code, configuration) between two slots. After swapping, the `production` slot has the new version and `staging` has the old version. However, settings marked as "slot settings" (also called "deployment slot settings" or "sticky settings") are NOT swapped — they stay with their respective slot. This is by design so that slot-specific configuration (like connection strings pointing to a staging database, feature flags, etc.) remains tied to the slot, not the application code.

- **A is wrong.** This describes the state BEFORE the swap, not after. A swap exchanges the content between slots, so the new version moves from staging to production, and the old version moves from production to staging.

- **B is wrong.** The first part is correct (production gets new code, staging gets old code), but the claim about slot settings is wrong. Slot settings (those marked as "deployment slot setting") do NOT swap — they are "sticky" to their slot. Only non-slot-specific settings swap with the application code.

- **D is wrong.** A swap does not duplicate code. It exchanges the content between the two slots. After the swap, each slot has what the other slot previously had (except for slot-sticky settings).

</details>

---

### Q28. App Service — Scaling

**Difficulty:** Hard

**Scenario:** Your company runs a web application on an Azure App Service Plan (Standard S1 tier, 1 instance). During business hours (9 AM - 5 PM), the application experiences high traffic that requires 4 instances. Outside business hours, 1 instance is sufficient.

The finance team also reports that during the annual Black Friday sale (one day per year), traffic spikes require up to 10 instances. The S1 tier supports a maximum of 10 instances.

Which scaling configuration BEST meets these requirements?

A. Configure autoscale with a CPU-based rule: scale out to 4 instances when CPU > 60%, scale in to 1 when CPU < 20%. During Black Friday, manually increase the instance count to 10.

B. Configure autoscale with a scheduled profile for business hours (4 instances) and a default profile (1 instance). Create a recurring profile for Black Friday with 10 instances.

C. Configure autoscale with a scheduled profile for business hours (minimum 4 instances, maximum 10 instances), a default profile (1 instance), and a fixed-date profile for Black Friday (minimum 10 instances).

D. Upgrade to Premium P1 tier and configure autoscale with metric-based rules only.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: C**

**Explanation:**

- **C is correct.** Azure autoscale supports three types of profiles: (1) **Default profile** — used when no other profile matches, (2) **Recurring profiles** — based on a schedule (days of week, times), and (3) **Fixed-date profiles** — for specific date/time ranges. The best configuration uses:
  - A **default profile** with 1 instance (for off-hours).
  - A **recurring profile** for weekday business hours (9 AM - 5 PM) with a minimum of 4 instances and a maximum of 10 (allowing additional metric-based scaling if needed).
  - A **fixed-date profile** for Black Friday with a minimum of 10 instances, ensuring all 10 instances are running before the traffic spike hits. Fixed-date profiles override recurring profiles for their specific date range.

- **A is wrong.** CPU-based autoscaling is reactive — it scales AFTER CPU increases, which means users experience degraded performance during the ramp-up period. Using scheduled scaling ensures instances are already running before business hours begin. Also, manually increasing instances for Black Friday is error-prone and requires human intervention. A fixed-date profile is automated and reliable.

- **B is wrong.** Recurring profiles work for repeating schedules (like business hours), but Black Friday is an annual event on a specific date, not a repeating weekly pattern. A "recurring profile for Black Friday" would need to be a fixed-date profile instead. Additionally, setting exactly 4 instances (not a minimum of 4) as a fixed count does not allow for additional scaling if traffic exceeds what 4 instances can handle on a busy day.

- **D is wrong.** Upgrading to Premium P1 is unnecessary if S1 meets the instance count requirements (S1 supports up to 10 instances). The Premium tier is more expensive and provides features like VNet integration and deployment slots that are not mentioned as requirements. Using only metric-based rules (without scheduled profiles) means scaling is reactive rather than proactive.

</details>

---

### Q29. Azure Container Registry — Authentication

**Difficulty:** Medium

You have an Azure Container Registry (ACR) named `contosoacr` with the Admin user DISABLED. A developer needs to push a Docker image to the registry from their local machine.

Which authentication method should the developer use?

A. `docker login contosoacr.azurecr.io` with the ACR admin username and password.

B. `az acr login --name contosoacr` after authenticating with `az login`.

C. `docker login contosoacr.azurecr.io` with a Microsoft Entra ID username and password directly.

D. No authentication is needed — ACR allows anonymous push by default.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** `az acr login --name contosoacr` authenticates to ACR using the Azure CLI's existing authentication context. The developer first runs `az login` to authenticate with Microsoft Entra ID, then `az acr login` exchanges that identity for a short-lived ACR access token and configures the local Docker daemon to use it. This is the recommended authentication method for interactive/development scenarios and works regardless of whether the admin user is enabled.

- **A is wrong.** The ACR admin user is explicitly DISABLED in this scenario. Admin credentials cannot be used when the admin user is disabled. Even when enabled, the admin user is not recommended for production or developer workflows — it provides a shared account with full push/pull access, which is a security risk.

- **C is wrong.** `docker login` does not directly support Microsoft Entra ID username/password authentication against ACR. You cannot use your Entra ID email and password directly with `docker login`. ACR authentication with Entra ID is facilitated through `az acr login` (which handles the token exchange), service principal credentials, or a managed identity — not by typing Entra ID credentials into `docker login`.

- **D is wrong.** ACR does NOT allow anonymous push. While ACR can be configured to allow anonymous pull (for public content distribution), push operations always require authentication. By default, both push and pull require authentication.

</details>

---

### Q30. Bicep — Template Features

**Difficulty:** Easy

Which statement about Bicep is TRUE?

A. Bicep is a separate deployment engine that bypasses Azure Resource Manager.

B. Bicep templates are transpiled to ARM template JSON before deployment and are processed by Azure Resource Manager.

C. Bicep can only deploy resources to a single resource group and does not support subscription-level or management-group-level deployments.

D. Bicep requires a separate runtime to be installed on Azure to process deployments.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Bicep is a domain-specific language (DSL) that provides a cleaner, more concise syntax for authoring ARM templates. Bicep files (`.bicep`) are transpiled (compiled) to standard ARM template JSON before being submitted to Azure Resource Manager for deployment. ARM remains the underlying deployment engine. Bicep provides syntactic improvements (type safety, modules, no JSON commas/brackets) while maintaining full compatibility with ARM.

- **A is wrong.** Bicep does NOT bypass Azure Resource Manager. It is a front-end language that compiles to ARM JSON. All deployments still go through ARM. Bicep has no separate deployment engine.

- **C is wrong.** Bicep supports deployments at ALL scopes supported by ARM: resource group, subscription, management group, and tenant. You specify the target scope using `targetScope` at the top of the Bicep file (e.g., `targetScope = 'subscription'`).

- **D is wrong.** Bicep transpilation happens client-side (on your development machine or in your CI/CD pipeline) using the Bicep CLI. The resulting ARM JSON is submitted to Azure Resource Manager, which is a built-in Azure service. No special runtime needs to be installed on Azure.

</details>

---

### Q31. Virtual Machines — Moving Between Resource Groups

**Difficulty:** Medium

You need to move a virtual machine named `web-vm` from `Source-RG` to `Dest-RG` within the same subscription. The VM has a managed OS disk, a managed data disk, a network interface, and a public IP address.

Which statement is TRUE about this move operation?

A. You can move only the VM; the managed disks, NIC, and public IP remain in the source resource group.

B. You must move the VM and ALL dependent resources (managed disks, NIC, public IP) together in the same move operation.

C. The VM must be stopped (deallocated) before it can be moved.

D. Moving the VM creates a new VM in the destination resource group and deletes the old one, causing downtime.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** When moving a VM between resource groups, you must include all dependent resources in the same move operation. This includes managed disks (OS and data), network interfaces, and public IP addresses associated with the VM. If you try to move just the VM without its dependent resources, the move validation will fail. Azure Resource Manager validates dependencies before executing the move.

- **A is wrong.** You cannot move the VM without its dependent resources. The move validator checks for resource dependencies and requires that linked resources (like disks attached to a VM) are included in the same move operation.

- **C is wrong.** VMs do NOT need to be stopped/deallocated to be moved between resource groups within the same subscription. The move is a control-plane operation that changes the resource's metadata (resource group association) without affecting the running state. The VM continues to run during the move. Note: cross-subscription moves of certain VM configurations may have additional requirements, but within the same subscription, deallocation is not required.

- **D is wrong.** Moving a resource does NOT create a new resource or delete the old one. The move changes the resource group association in Azure Resource Manager's metadata. The underlying infrastructure (compute, storage, networking) is unchanged. There is no downtime, no re-provisioning, and no data loss. Only the resource ID changes (because the resource group name is part of the resource ID path).

</details>

---

### Q32. App Service — Custom Domains and TLS

**Difficulty:** Hard

**Scenario:** You need to configure a custom domain `www.contoso.com` with a TLS/SSL certificate on your Azure App Service `contoso-app`. The domain is registered with a third-party registrar. Your App Service Plan is on the Standard S1 tier.

You have completed the following steps:
1. Created a CNAME record `www` pointing to `contoso-app.azurewebsites.net` at your DNS provider
2. Added the custom domain `www.contoso.com` in the App Service Custom Domains blade
3. Purchased an App Service Managed Certificate for `www.contoso.com`

The certificate is successfully issued. However, when users access `https://www.contoso.com`, they see a certificate error.

What is the MOST likely cause?

A. The App Service Managed Certificate does not support custom domains — only wildcard certificates are available.

B. The TLS/SSL binding has not been configured to associate the certificate with the custom domain.

C. The Standard S1 tier does not support TLS/SSL for custom domains; you need to upgrade to Premium.

D. The CNAME record needs to point to a custom domain verification ID, not to `azurewebsites.net`.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Adding a custom domain and creating/importing a certificate are separate steps from binding the certificate to the domain. After obtaining the certificate, you must create a TLS/SSL binding that associates the certificate with the custom domain. Without the binding, the App Service does not know to present the certificate when clients connect to `www.contoso.com` over HTTPS. You create the binding in the Custom Domains or TLS/SSL settings blade, choosing either SNI SSL or IP-based SSL binding type.

- **A is wrong.** App Service Managed Certificates DO support custom domains (both apex and subdomain). They are free certificates issued for specific custom domain names. They do NOT support wildcard certificates — that is actually a limitation of managed certificates, not a requirement. The certificate for `www.contoso.com` is a valid use case.

- **C is wrong.** The Standard S1 tier fully supports TLS/SSL for custom domains, including SNI SSL bindings (included at no extra cost) and IP-based SSL bindings. You do NOT need to upgrade to Premium for TLS. The minimum tier that supports custom domains with TLS is Basic B1 (or the legacy Shared tier for SNI only).

- **D is wrong.** The CNAME record `www` pointing to `contoso-app.azurewebsites.net` is the correct configuration for mapping a subdomain to an App Service. While Azure may require a domain verification TXT record (like `asuid.www` containing a verification ID) for domain ownership verification, the CNAME record itself should point to the App Service's default hostname. If domain verification failed, the custom domain would not have been added in step 2.

</details>

---

### Q33. Container Apps — Scaling

**Difficulty:** Hard

You deploy an Azure Container App that processes messages from an Azure Service Bus queue. The Container App needs to:
- Scale to 0 instances when there are no messages in the queue
- Scale up to a maximum of 20 instances based on queue length
- Each instance should process up to 5 messages concurrently

Which scaling configuration is correct?

A. Use an HTTP scaling rule with a concurrent requests trigger set to 5 and a maximum of 20 replicas.

B. Use a KEDA Azure Service Bus scaler with `messageCount: 5` as the trigger, minimum replicas set to 0, and maximum replicas set to 20.

C. Use a custom scaling rule based on CPU utilization (70% threshold) with minimum replicas set to 0 and maximum replicas set to 20.

D. Configure manual scaling with 20 replicas always running to ensure messages are processed immediately.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Azure Container Apps uses KEDA (Kubernetes-based Event-Driven Autoscaling) for event-driven scaling. For Service Bus queue processing, the KEDA Azure Service Bus scaler monitors the queue length and scales replicas accordingly. Setting `messageCount: 5` means the scaler will create one replica for every 5 messages in the queue (e.g., 50 messages → 10 replicas). Setting minimum replicas to 0 enables scale-to-zero when the queue is empty. Maximum replicas of 20 caps the upper limit. This is the native, purpose-built scaling mechanism for event-driven workloads in Container Apps.

- **A is wrong.** HTTP scaling rules are designed for HTTP-triggered workloads (web servers, APIs) where scaling is based on concurrent HTTP requests. A Service Bus queue processor does not receive HTTP requests — it pulls messages from a queue. HTTP scaling rules cannot monitor Service Bus queue length.

- **C is wrong.** CPU-based scaling is a general-purpose metric that does not directly correlate with queue depth. More importantly, CPU-based scaling rules in Container Apps do NOT support scaling to 0 replicas — at least 1 replica must be running to generate CPU metrics. Only event-driven (KEDA) triggers and HTTP triggers support scale-to-zero in Container Apps.

- **D is wrong.** Manual scaling with 20 always-running replicas wastes resources and cost when the queue is empty. The requirement explicitly states scale-to-zero capability, which manual scaling cannot provide. This approach also does not react to varying queue depths.

</details>

---

## Domain 4: Implement and Manage Virtual Networking (15-20%)

### Q34. VNet Peering — Transitivity

**Difficulty:** Medium

You have three virtual networks:
- `VNet-A` (10.1.0.0/16) in East US
- `VNet-B` (10.2.0.0/16) in East US
- `VNet-C` (10.3.0.0/16) in West US

You configure the following peering connections:
- `VNet-A` ↔ `VNet-B` (peering established)
- `VNet-B` ↔ `VNet-C` (global peering established)

A VM in `VNet-A` attempts to communicate with a VM in `VNet-C`.

What happens?

A. Communication succeeds because VNet peering is transitive — traffic flows through VNet-B.

B. Communication fails because VNet peering is NOT transitive. VNet-A can reach VNet-B and VNet-B can reach VNet-C, but VNet-A cannot reach VNet-C through VNet-B.

C. Communication fails because global VNet peering (cross-region) does not support transitive routing under any circumstances.

D. Communication succeeds if you enable "Allow Gateway Transit" on VNet-B and "Use Remote Gateways" on VNet-A and VNet-C.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** VNet peering is NOT transitive. Peering creates a direct relationship between two VNets only. Even though VNet-A can reach VNet-B, and VNet-B can reach VNet-C, VNet-A cannot automatically reach VNet-C through VNet-B. Each pair of VNets that needs to communicate must have a direct peering relationship, or you must implement a transit solution (like a hub VNet with an NVA/Azure Firewall, VPN Gateway, or Azure Virtual WAN).

- **A is wrong.** VNet peering is explicitly NOT transitive. This is one of the most commonly tested concepts on the AZ-104 exam. To enable VNet-A to VNet-C communication, you would need to either create a direct peering between them or implement a hub-spoke topology with routing through an NVA.

- **C is wrong.** The statement that global peering "does not support transitive routing under any circumstances" is misleading. The issue is not specific to global peering — ALL VNet peering (regional and global) is non-transitive. The cross-region nature of the VNet-B ↔ VNet-C peering is not the reason communication fails; the non-transitive nature of peering is the reason.

- **D is wrong.** "Allow Gateway Transit" and "Use Remote Gateways" are features that allow peered VNets to share a VPN Gateway or ExpressRoute Gateway. This enables spoke VNets to use a hub VNet's gateway for on-premises connectivity, not for VNet-to-VNet transitive routing. Even with gateway transit enabled, VNet-A would not automatically be able to reach VNet-C through VNet-B. You would need a VPN Gateway with proper route configuration, UDRs, and an NVA or Azure Firewall in VNet-B to achieve transit routing.

</details>

---

### Q35. Network Security Groups — Rule Evaluation

**Difficulty:** Easy

You have a VM with a NIC that has an NSG (`NIC-NSG`) associated with it. The NIC is in a subnet that also has an NSG (`Subnet-NSG`) associated with it.

`Subnet-NSG` has a rule allowing inbound TCP port 443 from any source (priority 100).
`NIC-NSG` has a rule denying inbound TCP port 443 from any source (priority 100).

An external client sends an HTTPS request (TCP 443) to the VM's public IP.

What happens?

A. The request is allowed because the Subnet-NSG Allow rule is evaluated first and takes precedence.

B. The request is denied because NSG rules are evaluated independently, and BOTH the subnet NSG and NIC NSG must allow the traffic.

C. The request is allowed because Allow rules always take precedence over Deny rules at the same priority.

D. The request is denied because the NIC-NSG is "closer" to the VM and its rules override the Subnet-NSG rules.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** When both a subnet NSG and a NIC NSG are associated, inbound traffic is evaluated by the subnet NSG FIRST, then by the NIC NSG. For traffic to reach the VM, it must be allowed by BOTH NSGs. In this case, the Subnet-NSG allows TCP 443 (passes first check), but the NIC-NSG denies TCP 443 (fails second check). The request is denied. For outbound traffic, the order is reversed: NIC NSG first, then subnet NSG.

- **A is wrong.** The Subnet-NSG does not "take precedence." Both NSGs are evaluated independently in sequence. The Subnet-NSG allowing the traffic only means it passes the first gate — it must still pass the NIC-NSG check.

- **C is wrong.** Allow and Deny rules do not have a hierarchical precedence relationship across different NSGs. Within a SINGLE NSG, rules are evaluated in priority order (lowest number first), and the first matching rule wins (whether Allow or Deny). But across two NSGs (subnet and NIC), both must independently allow the traffic.

- **D is wrong.** While the NIC-NSG does deny the traffic in this scenario, the reasoning is wrong. It is not because NIC is "closer" and overrides Subnet-NSG. Both NSGs are independent — neither overrides the other. If the NIC-NSG allowed and the Subnet-NSG denied, the traffic would also be blocked. The correct concept is that both must allow, not that one overrides the other.

</details>

---

### Q36. Azure Load Balancer — SKUs and Features

**Difficulty:** Medium

You need to deploy an Azure Load Balancer that meets the following requirements:
- Distribute traffic across VMs in multiple Availability Zones
- Support more than 300 instances in the backend pool
- Use a static public IP address

Which Load Balancer SKU should you use, and why?

A. Basic SKU — it supports Availability Zones and up to 300 backend pool instances.

B. Standard SKU — it supports Availability Zones, up to 1,000 backend pool instances, and static public IPs.

C. Basic SKU with a static public IP — zone redundancy is available on both SKUs.

D. Standard SKU is required, but it only supports up to 300 backend pool instances.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** The Standard Load Balancer SKU supports:
  - **Availability Zones:** Zone-redundant and zonal frontends for high availability across zones.
  - **Backend pool size:** Up to 1,000 instances (the Basic SKU is limited to 300).
  - **Static public IP:** Standard SKU public IPs are static by default.
  - Additional features: Global load balancing, outbound rules, HA ports, secure by default (backend VMs must have an NSG to allow traffic).

- **A is wrong.** The Basic SKU does NOT support Availability Zones. Basic Load Balancer is limited to a single availability set or a single scale set in the backend. It also supports a maximum of 300 backend pool instances, which does not meet the "more than 300" requirement.

- **C is wrong.** The Basic SKU does NOT support zone redundancy. Zone-redundant frontend IPs are exclusive to the Standard SKU. Additionally, Basic SKU public IPs are dynamic by default (static is available but the zone limitation remains).

- **D is wrong.** The Standard SKU supports up to 1,000 backend pool instances, not 300. The 300-instance limit applies to the Basic SKU.

</details>

---

### Q37. Azure DNS — Record Types

**Difficulty:** Easy

Your company owns the domain `contoso.com` and hosts DNS in Azure DNS. You need to configure email delivery so that mail servers know where to route emails sent to `@contoso.com` addresses.

Which DNS record type should you create?

A. A record pointing to the mail server's IP address

B. CNAME record aliasing `contoso.com` to the mail server hostname

C. MX record pointing to the mail server hostname with a priority value

D. TXT record containing the mail server configuration

<details>
<summary><b>Answer</b></summary>

**Correct Answer: C**

**Explanation:**

- **C is correct.** MX (Mail Exchange) records specify the mail server responsible for accepting email messages on behalf of a domain. An MX record includes a priority value (lower number = higher priority) and the hostname of the mail server. For example: `contoso.com MX 10 mail.contoso.com`. When someone sends email to `user@contoso.com`, the sending mail server queries the MX record for `contoso.com` to determine where to deliver the message.

- **A is wrong.** An A record maps a hostname to an IPv4 address. While you might create an A record for `mail.contoso.com` pointing to the mail server's IP, an A record for `contoso.com` itself does not direct email routing. Mail servers look up MX records, not A records, to determine email routing. (An A record is used as a fallback only if no MX record exists, but this is not the correct or recommended configuration.)

- **B is wrong.** A CNAME record creates an alias from one hostname to another. CNAME records cannot be created at the zone apex (`contoso.com`) per DNS standards (RFC 1034). Even if it could, CNAME records are not used for email routing — MX records serve that purpose.

- **D is wrong.** TXT records contain arbitrary text and are used for verification, SPF (Sender Policy Framework), DKIM, and DMARC email authentication policies. While TXT records are important for email security and anti-spoofing, they do not direct where email should be delivered. Email routing requires MX records.

</details>

---

### Q38. Service Endpoints vs. Private Endpoints

**Difficulty:** Hard

**Scenario:** Your security team is evaluating two approaches to secure access to an Azure SQL Database from VMs in a VNet:

**Option 1:** Enable a Service Endpoint for `Microsoft.Sql` on the VM's subnet and configure the SQL Database firewall to allow the VNet/subnet.

**Option 2:** Create a Private Endpoint for the Azure SQL Database in the VM's subnet.

Which TWO statements correctly describe differences between these approaches? (Choose 2)

A. Service Endpoints keep traffic on the Microsoft backbone network but the SQL Database's public endpoint is still used. Private Endpoints assign a private IP from the VNet's address space to the SQL Database, eliminating the public endpoint usage.

B. Service Endpoints require changes to the SQL Database firewall rules. Private Endpoints do not require SQL Database firewall changes because traffic arrives on a private IP.

C. Service Endpoints can be used to access SQL databases from on-premises networks connected via VPN. Private Endpoints cannot be accessed from on-premises networks.

D. Private Endpoints are free and have no additional cost. Service Endpoints have a per-hour charge.

E. Service Endpoints and Private Endpoints provide identical security postures — the choice is purely a matter of preference.

<details>
<summary><b>Answer</b></summary>

**Correct Answers: A, B**

**Explanation:**

- **A is correct.** With Service Endpoints, traffic from the VNet to Azure SQL is routed through the Microsoft backbone (not the public internet), improving security and reducing latency. However, the traffic still arrives at the SQL Database's PUBLIC endpoint IP address — the source IP is changed to the VNet's private IP in the service's view, but the destination remains public. With Private Endpoints, the Azure SQL Database is assigned a PRIVATE IP address from the VNet's subnet. Traffic goes directly to this private IP, and the public endpoint can optionally be disabled entirely.

- **B is correct.** With Service Endpoints, you must configure the Azure SQL Database firewall to allow the specific VNet and subnet (a "virtual network rule"). Without this firewall rule, even with the service endpoint enabled, the SQL Database will reject the connection. With Private Endpoints, traffic arrives on a private IP within the VNet, bypassing the SQL Database's public firewall entirely. The firewall rules apply only to connections arriving at the public endpoint, so Private Endpoint connections are not subject to them.

- **C is wrong.** This is the opposite of reality for Private Endpoints. Private Endpoints CAN be accessed from on-premises networks connected via VPN or ExpressRoute, because the private endpoint has a private IP in the VNet that is routable from on-premises. Service Endpoints, on the other hand, CANNOT be used from on-premises networks — they only work for traffic originating from within the Azure VNet's subnet.

- **D is wrong.** Private Endpoints are NOT free — they incur an hourly charge for the endpoint resource plus data processing charges (per GB). Service Endpoints are free — there is no additional charge for enabling a service endpoint on a subnet.

- **E is wrong.** The security postures are different. Private Endpoints provide stronger isolation because they bring the service into the VNet with a private IP, allowing the public endpoint to be disabled entirely. Service Endpoints improve routing security but still rely on the public endpoint. Private Endpoints also support access from on-premises networks and provide DNS-based resolution to private IPs.

</details>

---

### Q39. User-Defined Routes (UDR)

**Difficulty:** Medium

You have a hub-spoke network topology:
- Hub VNet (10.0.0.0/16) contains a Network Virtual Appliance (NVA) firewall at IP 10.0.1.4
- Spoke VNet (10.1.0.0/16) is peered with the Hub VNet
- Spoke VNet has a subnet `App-Subnet` (10.1.1.0/24) with VMs that need all internet-bound traffic routed through the NVA

Which UDR configuration should you apply to `App-Subnet`?

A. Create a route table with route: Address prefix `0.0.0.0/0`, Next hop type `Virtual appliance`, Next hop address `10.0.1.4`. Associate the route table with `App-Subnet`.

B. Create a route table with route: Address prefix `10.0.0.0/16`, Next hop type `Virtual appliance`, Next hop address `10.0.1.4`. Associate the route table with `App-Subnet`.

C. Create a route table with route: Address prefix `0.0.0.0/0`, Next hop type `Internet`. Associate the route table with the Hub VNet's NVA subnet.

D. Configure the NVA as a default gateway in the OS network settings of each VM in `App-Subnet`.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: A**

**Explanation:**

- **A is correct.** The address prefix `0.0.0.0/0` is the default route, which matches all internet-bound traffic. Setting the next hop type to `Virtual appliance` with the NVA's IP address (`10.0.1.4`) forces all internet-bound traffic from `App-Subnet` through the NVA firewall. The route table must be associated with the `App-Subnet` where the VMs reside. The NVA must also have IP forwarding enabled (both at the Azure NIC level and within the OS).

- **B is wrong.** The address prefix `10.0.0.0/16` only matches traffic destined for the Hub VNet's address space, not internet-bound traffic. This route would send Hub-VNet-bound traffic through the NVA (creating a routing loop if the NVA is in `10.0.0.0/16`), but it would not capture internet-bound traffic (which needs `0.0.0.0/0`).

- **C is wrong.** This route is applied to the WRONG subnet and has the WRONG next hop. Applying a `0.0.0.0/0` route with next hop `Internet` to the NVA's subnet would send the NVA's own internet traffic directly out, but it does nothing for the spoke VMs. The UDR needs to be applied to the `App-Subnet` where the source VMs reside, not to the NVA's subnet.

- **D is wrong.** Azure networking is software-defined at the platform level. You do not configure default gateways in the guest OS to control Azure routing. Azure VMs use DHCP to receive their network configuration from the Azure fabric, and routing is controlled through Azure route tables (UDRs) and system routes. Modifying guest OS network settings for gateway configuration can break connectivity and is not the correct approach.

</details>

---

### Q40. Azure Bastion

**Difficulty:** Easy

Your security team mandates that administrators must NOT use public IP addresses on VMs for remote management. They need SSH and RDP access to VMs in a VNet from the Azure portal.

Which solution should you implement?

A. Configure a VPN Gateway and require administrators to connect via Point-to-Site VPN before accessing VMs.

B. Deploy Azure Bastion in the VNet and access VMs through the Azure portal using the Bastion service.

C. Deploy a jump box VM with a public IP and restrict access using NSG rules to only the administrators' IP addresses.

D. Enable Just-In-Time (JIT) VM access in Microsoft Defender for Cloud, which temporarily opens SSH/RDP ports.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Azure Bastion provides secure RDP and SSH connectivity to VMs directly from the Azure portal over TLS (port 443). VMs do not need public IP addresses, and no special client software is required. Bastion is deployed into a dedicated subnet (`AzureBastionSubnet`) in the VNet and connects to VMs using their private IP addresses. Administrators access VMs through the portal's "Connect via Bastion" option in their browser.

- **A is wrong.** A VPN Gateway with Point-to-Site VPN does allow private access to VMs without public IPs. However, it requires VPN client software on each administrator's machine, certificate or authentication configuration, and ongoing VPN management. It does not provide access "from the Azure portal" as required. It is a valid approach but more complex and does not match the stated requirements.

- **C is wrong.** This directly violates the requirement that VMs must NOT have public IP addresses. A jump box with a public IP is a legacy approach that exposes an attack surface, even with NSG restrictions. It also requires managing and patching the jump box VM.

- **D is wrong.** JIT VM access temporarily opens management ports (SSH/RDP) through NSG rules when an administrator requests access. However, JIT still requires the VM to have a public IP address (or the administrator to have network connectivity to the VM's private IP). JIT alone does not eliminate the need for public IPs — it only limits the time window when ports are open. JIT can be used in conjunction with Bastion for defense-in-depth, but it does not replace the need for Bastion in this scenario.

</details>

---

### Q41. Application Security Groups (ASGs)

**Difficulty:** Medium

You have a VNet with the following VMs:
- 3 web server VMs (tagged as web tier)
- 2 application server VMs (tagged as app tier)
- 1 database server VM (tagged as db tier)

You need to create NSG rules that:
1. Allow internet traffic to web servers on port 443 only
2. Allow web servers to communicate with app servers on port 8080 only
3. Allow app servers to communicate with the database server on port 1433 only
4. Deny all other inter-tier traffic

What is the MOST efficient way to implement this using Application Security Groups?

A. Create three ASGs (`Web-ASG`, `App-ASG`, `DB-ASG`), assign each VM's NIC to the appropriate ASG, and create NSG rules using ASGs as source and destination instead of IP addresses.

B. Create three separate NSGs (one per tier) with rules specifying individual VM IP addresses.

C. Create a single NSG with rules using the VNet address ranges as source and destination.

D. Create three ASGs and three separate NSGs, one NSG per subnet, with rules using only IP addresses.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: A**

**Explanation:**

- **A is correct.** Application Security Groups allow you to group VMs logically and use those groups in NSG rules instead of explicit IP addresses. Create `Web-ASG`, `App-ASG`, and `DB-ASG`, then assign each VM's NIC to the appropriate ASG. The NSG rules would be:
  1. Allow: Source `Internet`, Destination `Web-ASG`, Port 443
  2. Allow: Source `Web-ASG`, Destination `App-ASG`, Port 8080
  3. Allow: Source `App-ASG`, Destination `DB-ASG`, Port 1433
  4. Deny: Source `VirtualNetwork`, Destination `VirtualNetwork`, Port any (lower priority)

  This approach is maintainable — when new VMs are added to a tier, you simply assign their NIC to the appropriate ASG, and existing rules automatically apply.

- **B is wrong.** Using individual IP addresses in NSG rules is error-prone and does not scale. Every time a VM is added, removed, or its IP changes, rules must be manually updated. ASGs abstract away IP management.

- **C is wrong.** Using VNet address ranges as source/destination does not provide the granularity needed for inter-tier rules. A VNet range includes all tiers, so you cannot distinguish between web, app, and database servers in the rules. This approach would either be too permissive or require complex CIDR-based subnet rules.

- **D is wrong.** Creating three ASGs but then using IP addresses in the NSG rules defeats the purpose of ASGs. ASGs are designed to be used AS the source and destination in NSG rules, replacing IP addresses. Creating one NSG per subnet with IP-based rules is the manual approach that ASGs are meant to simplify.

</details>

---

### Q42. Private DNS Zones and Virtual Network Links

**Difficulty:** Hard

You deploy a Private Endpoint for an Azure Storage Account (`storagecontoso`) in a VNet. You need VMs in the VNet to resolve `storagecontoso.blob.core.windows.net` to the private endpoint's private IP address (10.1.2.5) instead of the public IP.

Which configuration is required?

A. Create a Private DNS Zone named `privatelink.blob.core.windows.net`, link it to the VNet with auto-registration enabled, and manually create an A record for `storagecontoso` pointing to 10.1.2.5.

B. Create a Private DNS Zone named `privatelink.blob.core.windows.net`, link it to the VNet, and enable the Private Endpoint's automatic DNS integration to create the A record.

C. Modify each VM's hosts file to add an entry mapping `storagecontoso.blob.core.windows.net` to 10.1.2.5.

D. Create a public Azure DNS zone for `blob.core.windows.net` and add an A record for `storagecontoso`.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** When creating a Private Endpoint, Azure can automatically integrate with a Private DNS Zone. The recommended approach is:
  1. Create a Private DNS Zone with the correct name for the service (for Blob Storage: `privatelink.blob.core.windows.net`).
  2. Link the Private DNS Zone to the VNet.
  3. During Private Endpoint creation, enable DNS integration, which automatically creates an A record in the Private DNS Zone mapping `storagecontoso` to the private IP.

  DNS resolution then works as follows: VMs query `storagecontoso.blob.core.windows.net` → Azure DNS resolves it to a CNAME `storagecontoso.privatelink.blob.core.windows.net` → The Private DNS Zone resolves this to 10.1.2.5.

- **A is wrong (partially).** The approach of creating the Private DNS Zone and linking it to the VNet is correct, but auto-registration should NOT be enabled in this context. Auto-registration is used for registering VM hostnames in private DNS zones, not for private endpoint records. The A record for the private endpoint should be created through the Private Endpoint's DNS integration (automatic), not manually. While a manual A record would work, it misses the point of automatic integration and would not automatically update if the private endpoint is recreated with a different IP.

- **C is wrong.** Modifying hosts files on individual VMs is not scalable, not manageable, and does not follow Azure best practices. Each new VM would require manual configuration, and changes to the private endpoint IP would require updating every VM. Private DNS Zones provide centralized, automatic DNS resolution.

- **D is wrong.** You cannot create a public Azure DNS zone for `blob.core.windows.net` — this domain is owned by Microsoft. Even if you could, public DNS zones resolve globally, which would affect resolution for all users, not just VMs in your VNet. Private DNS Zones are the correct mechanism for overriding public DNS resolution within the scope of linked VNets.

</details>

---

## Domain 5: Monitor and Maintain Azure Resources (10-15%)

### Q43. Azure Monitor — Metrics vs. Logs

**Difficulty:** Easy

A developer asks you to set up monitoring for a web application. They want to:
1. See real-time CPU usage of the VM hosting the application
2. Query and analyze application error logs from the past 7 days using a query language

Which Azure Monitor components should you use for each requirement?

A. Azure Monitor Metrics for both requirements — metrics can store both numerical data and log text.

B. Azure Monitor Metrics for CPU usage and Azure Monitor Logs (Log Analytics workspace) for error log analysis.

C. Azure Monitor Logs for both requirements — logs can handle both real-time metrics and historical data.

D. Application Insights for CPU usage and Azure Monitor Metrics for error log analysis.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** Azure Monitor has two fundamental data stores:
  - **Metrics:** Time-series numerical data collected at regular intervals. Ideal for real-time monitoring of performance counters like CPU, memory, disk, and network. Metrics are lightweight, near-real-time (1-minute granularity), and visualized through Metrics Explorer.
  - **Logs:** Rich, structured/unstructured data stored in a Log Analytics workspace. Queried using Kusto Query Language (KQL). Ideal for complex analysis, correlation, and querying historical data. Application error logs are ingested into Logs and can be analyzed with KQL queries spanning any time range.

- **A is wrong.** Azure Monitor Metrics stores only numerical time-series data (e.g., CPU percentage, request count). It cannot store log text, error messages, or unstructured data. Metrics does not support a query language for analyzing text-based logs.

- **C is wrong.** While Azure Monitor Logs CAN receive metrics data (by sending metrics to a Log Analytics workspace), Logs is not the optimal tool for real-time metrics visualization. Logs has higher ingestion latency and is designed for analytical queries, not real-time dashboards. Metrics Explorer provides a faster, more responsive experience for real-time CPU monitoring.

- **D is wrong.** Application Insights monitors application performance and telemetry (request rates, response times, exceptions). While it can track CPU usage, it is an application-level tool, not the primary tool for VM-level CPU monitoring. Azure Monitor Metrics (or VM Insights) is the appropriate tool for VM CPU metrics. Additionally, Azure Monitor Metrics cannot store or analyze error log text.

</details>

---

### Q44. Alert Rules and Action Groups

**Difficulty:** Medium

You need to configure an alert that notifies the operations team via email and automatically scales up an App Service Plan when the average response time exceeds 5 seconds for more than 10 minutes.

Which components do you need to configure? (Choose 2)

A. A metric alert rule on the App Service with the condition: Average response time > 5 seconds, aggregation window 10 minutes.

B. A log search alert rule querying Application Insights for response time data.

C. An action group containing an email action (for the operations team) and an Azure Automation runbook action (to scale the App Service Plan).

D. An action group containing only an email action, plus a separate autoscale rule for the App Service Plan.

E. An Azure Monitor workbook that displays response time and triggers alerts.

<details>
<summary><b>Answer</b></summary>

**Correct Answers: A, C**

**Explanation:**

- **A is correct.** A metric alert rule is the appropriate alert type for monitoring a performance metric like response time. You configure the signal as the App Service's "Response Time" (or "Http Server Errors" depending on the exact metric), the condition as "Average greater than 5 seconds," and the evaluation period/frequency to cover 10 minutes. Metric alerts evaluate at regular intervals and trigger when the condition is met.

- **C is correct.** An action group defines WHAT HAPPENS when an alert fires. A single action group can contain multiple actions of different types. In this case, you need: (1) an Email action to notify the operations team, and (2) an Automation Runbook action to execute a runbook that scales up the App Service Plan (e.g., changing the SKU or instance count). Both actions execute when the alert triggers.

- **B is wrong.** A log search alert queries Log Analytics workspace or Application Insights using KQL. While this can work for response time analysis, metric alerts are more efficient and lower-latency for monitoring standard platform metrics like response time. Log alerts are better suited for complex queries involving multiple data sources or custom log analysis.

- **D is wrong.** While having a separate autoscale rule is a valid scaling mechanism, the question asks to scale "when response time exceeds 5 seconds" as triggered by the alert. The most direct solution is an Automation runbook in the action group that executes the scale-up. Additionally, this option's action group only has email, so it does not handle the automatic scaling requirement.

- **E is wrong.** Azure Monitor workbooks are visualization and reporting tools — they display data in dashboards and interactive reports. Workbooks do not trigger alerts or execute actions. Alerts are configured through Alert Rules, not workbooks.

</details>

---

### Q45. Azure Backup — Recovery Services Vault

**Difficulty:** Medium

You need to back up an Azure VM named `prod-vm` in the `East US` region. The VM runs a SQL Server database that requires application-consistent backups.

Which statement is TRUE about configuring Azure Backup for this VM?

A. The Recovery Services vault can be in any Azure region — it does not need to be in the same region as the VM.

B. The Recovery Services vault must be in the same region as the VM (`East US`), and Azure Backup's VM backup automatically provides application-consistent backups for SQL Server by invoking VSS (Volume Shadow Copy Service) on Windows VMs.

C. You must install the Azure Backup agent (MARS agent) on the VM to perform application-consistent backups of SQL Server.

D. Azure Backup only supports crash-consistent backups for Azure VMs; application-consistent backups require a third-party solution.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** A Recovery Services vault must be in the SAME region as the resources it protects (with some exceptions for cross-region restore). For Azure VM backup, the vault must be in `East US`. Azure VM backup automatically creates application-consistent backups for Windows VMs by leveraging VSS (Volume Shadow Copy Service). VSS coordinates with VSS-aware applications (like SQL Server) to ensure data is in a consistent state before the snapshot is taken. This means SQL Server databases are backed up in a transactionally consistent state.

- **A is wrong.** The Recovery Services vault MUST be in the same region as the VM being backed up. You cannot back up a VM in East US using a vault in West US. This is a fundamental requirement of Azure Backup for VMs. (Cross-region restore is a feature that allows restoring to a secondary region from GRS-enabled vaults, but the primary vault must still be co-located with the source VM.)

- **C is wrong.** The MARS (Microsoft Azure Recovery Services) agent is used for backing up files and folders from on-premises machines or Azure VMs to a Recovery Services vault. For full Azure VM backup (including application-consistent snapshots), you use the Azure VM backup extension, not the MARS agent. The VM backup extension is automatically installed when you configure backup for the VM — no manual installation is needed. For SQL Server-specific backup with advanced features (point-in-time restore, log backup), you can use "Azure Backup for SQL Server in Azure VMs," which uses a dedicated extension, but basic application-consistent VM backup does not require MARS.

- **D is wrong.** Azure Backup fully supports application-consistent backups for Azure VMs. On Windows, it uses VSS; on Linux, it uses pre/post scripts. This is a core feature of Azure VM backup, not a limitation. Crash-consistent backups are a fallback when VSS fails or when pre/post scripts are not configured on Linux.

</details>

---

### Q46. Azure Site Recovery — Failover

**Difficulty:** Hard

**Scenario:** Your company uses Azure Site Recovery (ASR) to replicate VMs from the `East US` (primary) region to `West US` (secondary) region. A major outage occurs in East US.

You need to fail over the VMs to West US with the least amount of data loss possible.

What should you do?

A. Perform a **planned failover** from East US to West US, which ensures zero data loss by synchronizing the latest changes before failover.

B. Perform a **failover** (unplanned) using the latest recovery point, accepting that there may be some data loss since the primary region is unavailable.

C. Perform a **test failover** to West US, verify the VMs work, then perform a planned failover.

D. Wait for Microsoft to restore the East US region, then perform a planned failover.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** During a region outage, you cannot perform a planned failover because it requires the primary region to be accessible for final data synchronization. In a real disaster, you perform an **unplanned failover** using the most recent available recovery point. ASR provides multiple recovery points: latest processed (most recent point with processed data, lowest RTO), latest app-consistent (most recent application-consistent point), and latest (most recent point, potentially with the least data loss but longer processing time). Some data loss (measured by RPO) may occur because the most recent changes may not have been replicated before the outage.

- **A is wrong.** A planned failover requires the primary site to be running so it can complete final replication and ensure zero data loss. Since East US is experiencing a major outage, the primary VMs are unavailable, and a planned failover cannot complete. Planned failovers are used for anticipated events (like planned maintenance or migration), not actual disasters.

- **C is wrong.** A test failover creates VMs in an isolated network in the target region for validation purposes — it does not actually redirect production traffic. Performing a test failover during a real disaster wastes time and does not restore production services. Test failovers are part of disaster recovery DRILLS, not actual disaster response. Additionally, as stated in option A, a planned failover cannot be performed during an outage.

- **D is wrong.** Waiting for Microsoft to restore the region defeats the purpose of disaster recovery. ASR exists precisely so you can fail over to the secondary region when the primary is unavailable. Depending on the severity of the outage, restoration could take hours or days, during which your application would be completely unavailable. The correct action is to fail over immediately.

</details>

---

### Q47. Network Watcher — Diagnostics

**Difficulty:** Medium

A VM in `Subnet-A` of `VNet-1` cannot reach an Azure SQL Database using its public endpoint. You need to diagnose the issue.

Which Network Watcher tools should you use FIRST? (Choose 2)

A. IP Flow Verify — to check if NSG rules are blocking the outbound traffic from the VM.

B. Connection Troubleshoot — to test the end-to-end connectivity from the VM to the SQL Database endpoint.

C. Traffic Analytics — to analyze historical traffic patterns to the SQL Database.

D. Packet Capture — to capture all network packets on the VM's NIC.

E. Topology — to view the network topology diagram.

<details>
<summary><b>Answer</b></summary>

**Correct Answers: A, B**

**Explanation:**

- **A is correct.** IP Flow Verify checks whether a packet is allowed or denied by the NSG rules associated with a VM's NIC and subnet. You specify the source VM, direction (outbound), protocol (TCP), source IP/port, and destination IP/port (SQL Database public IP on port 1433). It quickly tells you which NSG rule is allowing or blocking the traffic. This is the fastest way to identify NSG-related issues.

- **B is correct.** Connection Troubleshoot tests end-to-end connectivity from a source (the VM) to a destination (the SQL Database endpoint). It checks NSG rules, routing, and network path, and reports where the connection fails (e.g., blocked by NSG, routing issue, destination unreachable). It provides a more comprehensive view than IP Flow Verify by testing the actual connection path.

- **C is wrong.** Traffic Analytics provides analysis of historical network traffic flow data over time. While useful for understanding traffic patterns and identifying anomalies, it is NOT a first-line diagnostic tool. It requires NSG flow logs to be enabled and data to be collected over time. For immediate troubleshooting, IP Flow Verify and Connection Troubleshoot are more appropriate.

- **D is wrong.** Packet Capture records raw network packets on a VM's NIC for detailed protocol-level analysis. While extremely powerful, it is an advanced diagnostic step that generates large amounts of data requiring analysis with tools like Wireshark. It is not the FIRST tool you should use — start with simpler tools (IP Flow Verify, Connection Troubleshoot) and escalate to packet capture only if needed.

- **E is wrong.** Topology provides a visual diagram of the network resources and their relationships. While helpful for understanding the network layout, it does not diagnose connectivity issues or test whether traffic is allowed or blocked.

</details>

---

### Q48. Azure Monitor Insights — VM Insights

**Difficulty:** Easy

You enable VM Insights for a production VM. Which data does VM Insights collect and visualize?

A. Only CPU and memory metrics from Azure platform metrics (no agent required).

B. Detailed performance data (CPU, memory, disk, network), running processes, and network dependencies, using the Azure Monitor Agent and the Dependency Agent.

C. Only network traffic logs and flow data.

D. Application-level telemetry including HTTP request traces and database query performance.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** VM Insights provides comprehensive VM monitoring including:
  - **Performance:** CPU utilization, available memory, disk IOPS, disk latency, network bytes sent/received — collected by the Azure Monitor Agent (AMA) sending data to a Log Analytics workspace.
  - **Map (dependencies):** Automatically discovers running processes and network dependencies between VMs, showing which processes are communicating with which endpoints. This requires the Dependency Agent in addition to the Azure Monitor Agent.
  VM Insights provides pre-built workbooks and visualizations for these data sets.

- **A is wrong.** While Azure platform metrics (host-level CPU, network, disk) are available without an agent, VM Insights provides DEEPER guest-OS-level metrics and process-level data that require the Azure Monitor Agent. VM Insights goes beyond basic platform metrics to include in-guest performance counters and dependency mapping.

- **C is wrong.** Network traffic logs and flow data are handled by NSG Flow Logs and Traffic Analytics, not VM Insights. VM Insights shows network dependency maps (which processes connect to which endpoints), but it does not capture detailed network flow logs.

- **D is wrong.** Application-level telemetry (HTTP requests, database queries, exceptions, traces) is collected by Application Insights, not VM Insights. VM Insights operates at the infrastructure level (VM performance and dependencies), while Application Insights operates at the application level.

</details>

---

### Q49. Backup Policies — Retention and Frequency

**Difficulty:** Hard

**Scenario:** Your organization has the following backup requirements for Azure VMs:
- Daily backups at 2:00 AM UTC
- Retain daily backups for 30 days
- Retain weekly backups (every Sunday) for 12 weeks
- Retain monthly backups (first Sunday of each month) for 12 months
- Retain yearly backups (first Sunday of January) for 3 years

You configure a backup policy in the Recovery Services vault. After 6 months of operation, the IT manager asks: "How many total recovery points exist for a VM backed up under this policy?"

What is the MOST accurate answer?

A. Exactly 30 recovery points — one for each daily retention point.

B. The number varies but is approximately 30 daily + 12 weekly + 6 monthly + 1 yearly = 49 recovery points, minus overlapping points.

C. Exactly 180 recovery points — one for every day in the 6-month period.

D. The exact number depends on the overlap between daily, weekly, monthly, and yearly retention. A single backup taken on the first Sunday of January satisfies daily, weekly, monthly, AND yearly retention simultaneously, creating only ONE recovery point, not four.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: D**

**Explanation:**

- **D is correct.** Azure Backup does not create separate backup snapshots for daily, weekly, monthly, and yearly retention. A single backup job runs once per day (at 2:00 AM). The retention rules determine how long each recovery point is RETAINED, not how many separate backups are taken. When a single backup satisfies multiple retention rules (e.g., a backup taken on the first Sunday of January is simultaneously the daily backup, the weekly Sunday backup, the monthly first-Sunday backup, AND the yearly first-Sunday-of-January backup), only ONE recovery point exists, but it is retained for the LONGEST applicable retention period (3 years in this case). The total number of recovery points is less than the sum of retention settings because of these overlaps.

- **A is wrong.** 30 recovery points would only account for the daily retention. It ignores the weekly, monthly, and yearly recovery points that are retained longer than 30 days. After 6 months, you would have older weekly and monthly points beyond the 30-day daily window.

- **B is wrong.** While the logic of summing retention categories "minus overlaps" is directionally correct, this answer implies there are separate recovery points for each category. A backup on a Sunday is ONE recovery point that counts toward both daily and weekly retention, not two separate recovery points.

- **C is wrong.** Azure Backup does not retain a recovery point for every single day across the entire 6-month period. The daily retention is 30 days, meaning daily recovery points older than 30 days are pruned (unless they are also retained by weekly, monthly, or yearly rules). Only a subset of recovery points beyond 30 days old are retained based on the weekly, monthly, and yearly rules.

</details>

---

### Q50. Azure Site Recovery — Replication Architecture

**Difficulty:** Medium

You are setting up Azure Site Recovery to replicate Azure VMs from the `East US` region to `West US`. The VMs use managed disks.

Which of the following describes how ASR replication works for Azure-to-Azure scenarios?

A. ASR installs a replication appliance VM in the source region that captures disk changes and sends them to the target region via a Site Recovery service endpoint.

B. ASR uses the Mobility Service extension on each source VM to capture disk-level changes, which are sent to cache storage accounts in the source region and then replicated to managed disks in the target region.

C. ASR takes periodic full-disk snapshots of the source VMs and copies the entire snapshot to the target region at each replication interval.

D. ASR uses Azure Blob replication (GRS) on the underlying storage accounts of the managed disks to replicate data to the paired region.

<details>
<summary><b>Answer</b></summary>

**Correct Answer: B**

**Explanation:**

- **B is correct.** For Azure-to-Azure VM replication, ASR works as follows:
  1. The **Mobility Service extension** is installed on each source VM (automatically when you enable replication).
  2. The Mobility Service captures disk write operations (changed blocks) on the source VM.
  3. Changed data is sent to a **cache storage account** in the SOURCE region.
  4. From the cache storage account, the data is replicated to the target **managed disks** (replica disks) in the target region.
  5. Recovery points are generated from the replicated data in the target region.
  This architecture ensures continuous replication with minimal impact on the source VM.

- **A is wrong.** ASR for Azure-to-Azure does NOT use a replication appliance VM. Replication appliances are used in VMware-to-Azure or Hyper-V-to-Azure scenarios (on-premises to Azure). For Azure-to-Azure, the Mobility Service extension on each VM handles replication directly — no intermediary appliance is needed.

- **C is wrong.** ASR does NOT use periodic full-disk snapshots for replication. It uses continuous replication of changed blocks (delta replication). After the initial full replication (which copies all disk data), only changed blocks are replicated. This is much more efficient than full-disk snapshots and provides lower RPO.

- **D is wrong.** ASR does NOT rely on Azure Blob Storage GRS or the managed disk platform's replication. Managed disks in Azure do not use GRS by default. ASR has its own replication mechanism using the Mobility Service and cache storage accounts. The replication is purpose-built for disaster recovery with specific RPO/RTO guarantees, not dependent on storage-level replication.

</details>
