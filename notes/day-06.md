# Day 6: Audit Walkthrough (not executed)

## Status
I could not run this lab. My Azure free subscription became disabled (read-only), so I could not create resources. This file is a walkthrough of the planned exercise. None of the results below are observed results, and I will run the lab once I have a working subscription.

## Goal
Act as the auditor: build a small environment with planted misconfigurations, find them with Azure CLI queries instead of clicking through the portal, write them up as audit findings, fix them, and retest.

## Planned environment (resource group rg-lab-audit)
1. A storage account with "Allow Blob anonymous access" enabled
2. A network security group with an inbound rule allowing RDP (port 3389) from Any
3. A user (Bob) assigned the Owner role on the resource group
4. Storage shared key access left at its default (enabled)

## Audit commands (names replaced with placeholders)

Check 1: storage account settings
```
az storage account list -g <resource-group> --query "[].{name:name, anonymousBlob:allowBlobPublicAccess, httpsOnly:enableHttpsTrafficOnly, minTls:minimumTlsVersion, sharedKey:allowSharedKeyAccess}" -o table
```

Check 2: inbound allow rules on the NSG
```
az network nsg rule list -g <resource-group> --nsg-name <nsg-name> --query "[?access=='Allow' && direction=='Inbound'].{name:name, source:sourceAddressPrefix, port:destinationPortRange, priority:priority}" -o table
```

Check 3: role assignments on the resource group
```
az role assignment list --resource-group <resource-group> --query "[].{who:principalName, role:roleDefinitionName, scope:scope}" -o table
```

The --query parameter takes a JMESPath expression that filters the JSON output down to the fields I care about, and -o table prints the result as a readable table. This makes checks repeatable and scalable, unlike clicking through each resource.

## Expected findings
| # | Finding | Evidence | Risk | Severity | Fix | Framework |
|---|---|---|---|---|---|---|
| 1 | Anonymous blob access allowed on the storage account | Check 1: anonymousBlob is true | Any container can be made public, exposing data to the internet | High | Disable anonymous access at the account level | NIST 800-53 AC-3, SC-7; CIS Azure Benchmark |
| 2 | RDP (3389) open to Any | Check 2: rule with source * and port 3389 | Exposes remote access to internet scanning and brute force | High | Delete the rule or restrict the source to a trusted IP | NIST 800-53 SC-7 |
| 3 | A user holds Owner on the resource group | Check 3: Owner role assigned | Can grant access and change anything, which breaks least privilege | High | Replace with Contributor or a narrower role | NIST 800-53 AC-6 |
| 4 | Storage shared key access enabled | Check 1: sharedKey true or default | Long-lived keys bypass Entra-based access control and are hard to audit | Medium | Disable key access and use Entra ID authorization | NIST 800-53 AC-3, IA-5 |

Severity ratings are my judgment. Open internet exposure and over-privileged access are rated High because they are direct paths to compromise. Shared key access is Medium because it needs a key to be leaked or misused first, and disabling it can break applications that depend on keys.

## Planned fixes and retest
1. Anonymous access: az storage account update --name <name> --resource-group <resource-group> --allow-blob-public-access false
2. RDP: delete the allow rule from the NSG
3. Owner: remove the Owner assignment and assign Contributor
4. Shared key access: disable "Allow storage account key access" (after checking that no application depends on keys)

Then rerun Checks 1 to 3 and confirm every finding is gone. A finding is not closed until it has been retested.

## Concepts reinforced from earlier days
- Day 1 and 2: scope and role assignments (finding 3)
- Day 4: NSG rules and open management ports (finding 2)
- Day 5: anonymous blob access and data-plane vs control-plane access (findings 1 and 4)

## Interview question
Q: You're asked to do a quick security review of a new Azure resource group. What do you check first, and how do you gather the evidence?

A: I would start with identity and exposure, since those are the fastest ways in. First I would list the role assignments on the resource group to find over-privileged accounts such as Owners. Then I would check network exposure: NSG rules that allow SSH or RDP from Any, and resources with public IPs. Then I would check data: storage accounts with anonymous access or shared keys enabled, and whether Key Vault access follows least privilege. I would collect the evidence with CLI queries instead of clicking, so it is repeatable and I can show exactly what I checked. Then I would document each issue with evidence, risk, severity and fix, and retest after remediation.

## What I will do next
- Run this exercise once I have a working Azure subscription.
- Turn the three checks into a script for my posture assessment project, so I can audit many resources at once instead of one by one.
