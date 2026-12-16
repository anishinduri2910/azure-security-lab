# Day 7: Weekly Review (Days 1-6)

## Result
Strong on RBAC and scope, control vs data plane, sign-in log analysis and NSG troubleshooting logic. One concept corrected (ResourceNotFound). Hands-on gaps remain because my Azure subscription became disabled: the custom NSG rule (Day 4) and the audit lab (Day 6) are not yet executed.

## Q1: Hierarchy and role assignments
Tenant (Entra ID, identities) -> management groups (optional) -> subscription -> resource group -> resource. A role assignment is security principal + role definition + scope. Reader at subscription scope is inherited by everything beneath it, including resources created later. Scope decides the blast radius. In my lab, assigning Reader at subscription scope let Alice see rg-lab-prod.

## Q2: Contributor limits
- Create a storage account in the resource group: works (after the Microsoft.Storage provider was registered, which is a subscription-level action).
- Assign a role: fails. Contributor cannot grant access. Owner, User Access Administrator and RBAC Administrator can.
- Create an Entra user: fails. Azure roles do not control the directory.

## Q3: Sign-in attack investigation
Entra ID > Monitoring > Sign-in logs. Filter by user, source IP or time range so failures and successes appear in sequence. Many 50126 failures (invalid credentials) from one source across many accounts, followed by a success, indicates password spray. A success with multifactor authentication means the second factor still protected the account. A single-factor success means likely compromise: reset the password, revoke sessions, review the account's activity.

## Q4: NSG troubleshooting
1. Network Watcher IP flow verify to see which rule decides.
2. Effective security rules on the NIC (subnet NSG and NIC NSG both apply).
3. Check priority, direction, protocol, port and source.
4. Check the path: public IP, route table, firewall or NVA (Connection troubleshoot and Next hop).
5. Check the VM: OS firewall and whether a service is listening.
IP flow verify checks NSG rules only. It can say Allowed while routing or the OS still blocks traffic.

## Q5: Key Vault
Owner is a control-plane role, so it can manage the vault but not read secrets. Reading secrets is a data-plane action that needs a role such as Key Vault Secrets User (assuming the RBAC permission model). For an application: Secrets User on its managed identity, scoped to the vault or a single secret. An Owner can assign themselves a data role, so role assignment events should be monitored.

## Q6: Storage anonymous access
- ResourceNotFound: the account allowed anonymous access but the container was private. Azure returns 404 so it does not confirm the file exists. It also appears for a wrong URL.
- PublicAccessNotPermitted: the account-level setting was disabled, so anonymous requests are refused outright.
- Company-wide: the built-in Azure Policy "Storage account public access should be disallowed", assigned at management group or subscription scope, in Audit mode first and then Deny.

## Q7: Quick resource group review
Identity first (role assignments, Owners), then network exposure (NSG rules open to 0.0.0.0/0, public IPs), then data (storage anonymous access and shared keys, Key Vault access), then logging (diagnostic settings). Collect evidence with repeatable CLI queries, export to JSON, and write findings with evidence, risk, severity and fix, then retest. I have designed this exercise but not yet run it.

## Q8: Why GRC to cloud security
(Write your own version using the story structure: what I did in GRC, the gap I noticed between documented and implemented controls, what I have built hands-on, and how my GRC skills add value. Use only true statements.)

## Corrections made this week
- Day 1: removed a claim that Reader was proven unable to create resources from a failed validation. It was later proven with an AuthorizationFailed error.
- Day 7: corrected my understanding of ResourceNotFound.

## Open items
- Run the open-SSH rule exercise (Day 4).
- Run the audit lab (Day 6).
- Resolve the disabled subscription.
