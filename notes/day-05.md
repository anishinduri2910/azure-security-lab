# Day 5: Protecting Data (Key Vault and Storage)

## Control plane vs data plane
- The control plane is managing a resource (creating or deleting a Key Vault, changing its settings). The data plane is reading and writing what is inside it (the secrets).
- As Owner of the subscription, I tried to create a secret in my Key Vault and got "You are unauthorized to view these contents." Owner gives control-plane rights but no data-plane rights.
- Fix: I assigned myself Key Vault Secrets Officer on the vault. After the role applied, I could create and read the secret.
- Vault permission model used: Azure role-based access control.

## Least privilege with Alice
- Gave Alice Key Vault Secrets User on the vault.
- She could read the secret value but could not create a new secret.
- Secrets User is the right role for an application or a junior user who only needs to read secrets. Secrets Officer is for people who manage secrets.
- Her access came from the role assignment on the vault itself, not from any other role she holds elsewhere.

## Storage account
- Created a general-purpose v2 storage account (Standard, LRS, South India) with the Blob primary service.
- Defaults I recorded:
  - Allow Blob anonymous access: Enabled on the new account
  - Require secure transfer: TODO (fill in only if you noted it)
  - Storage account key access: TODO
  - Minimum TLS version: TODO
- Finding: anonymous access was allowed at the account level by default, so the only thing keeping the container private was the container's own access level.

## Anonymous access: break and fix
1. Container set to Private: an anonymous request returned ResourceNotFound (404). Azure does not reveal that the file exists.
2. Container changed to "Blob (anonymous read access)": the same URL opened the file with no sign-in.
3. Container set back to Private: ResourceNotFound again.
4. Account setting "Allow Blob anonymous access" set to Disabled: the same URL returned PublicAccessNotPermitted.

The account-level setting is a guardrail. The container setting is a single lock that anyone with edit rights can flip. With the account setting disabled, no container can be made public by mistake.

## What I would do in a real environment
- Disable anonymous blob access at the account level and enforce it with Azure Policy so new accounts cannot drift.
- Store secrets in Key Vault, give applications Secrets User, and turn on diagnostic logging for the vault so secret reads are auditable.

## Cleanup
Deleted the resource group rg-lab-data and confirmed it was gone.

## GRC link
- NIST 800-53 SC-12 (key management), SC-28 (protection of data at rest), AC-3 (access enforcement), AC-6 (least privilege).
- CIS Azure Benchmark checks on public blob access and on storing secrets in Key Vault.

## Interview question
Q: An Owner on a subscription says they can't read a secret in a Key Vault. Why, and how would you fix it with least privilege?

A: Owner is a control-plane role, so it lets them manage the vault but not read what's inside it. Reading secrets is a data-plane action, and it needs a data role such as Key Vault Secrets User. For least privilege I'd give the person or application Secrets User, scoped to that one vault or even a single secret, and not Secrets Officer or any broader role. In my lab I saw this directly: as Owner I got 'unauthorized,' and after assigning myself Secrets Officer I could create and read the secret. Alice, with Secrets User, could read but not create.
