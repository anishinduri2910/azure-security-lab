# Day 4: Network Security (VNet, Subnet, NSG)

## Concepts
- A virtual network (VNet) is a private network in Azure. A subnet is a slice of it.
- A network security group (NSG) is a list of allow/deny rules. Each rule has a priority, source, destination, port, protocol and action.
- Rules are checked from the lowest priority number up, and the first match wins.
- An NSG can be attached to a subnet (covers everything in it) or to a single network interface.

## What I built
- Resource group rg-lab-net in South India.
- VNet vnet-lab (10.0.0.0/16) with one subnet snet-web (10.0.1.0/24).
- NSG nsg-web, attached to snet-web.
- A small Ubuntu VM (vm-web-01) in snet-web with no public IP, so nothing was reachable from the internet while I tested.

## Default inbound rules
| Priority | Rule | What it does |
|---|---|---|
| 65000 | AllowVnetInBound | Allows traffic between resources inside the same virtual network |
| 65001 | AllowAzureLoadBalancerInBound | Allows Azure load balancer health probes |
| 65500 | DenyAllInBound | Denies all other inbound traffic |
These can't be deleted, only overridden by a rule with a lower priority number. Because the last one is a deny, inbound traffic from the internet is blocked unless I add an allow rule.

## Testing with Network Watcher IP flow verify
Tested inbound TCP port 22 to the VM.
- Test 1, from an internet address: Access denied by DenyAllInBound.
- Test 2, from an address inside the VNet: Access allowed by AllowVnetInBound.
The difference is the source: the internet is blocked by the default deny, traffic from inside the VNet is allowed by the default VNet rule.

## Misconfiguration: SSH open to the world
TODO after Step 7: what rule I added (source Any, port 22, Allow, priority 100), what IP flow verify showed afterwards, and which rule decided.

## Fix
TODO after Step 8: restricted the source to a single trusted IP (/32), retested, and it was denied again for other addresses.

## Effective security rules
TODO after Step 9: which rule decided inbound SSH, and which NSG it came from.

## Mistakes and lessons
- My VM kept running overnight after the lab, which would have cost money. Lesson: finish and delete lab resources in the same sitting, and keep budget alerts on.
- The SSH private key is a credential. It stays out of GitHub.

## GRC link
NIST 800-53 SC-7 (boundary protection) and the CIS Azure Benchmark recommendation to restrict SSH and RDP from the internet.

## Interview question
Q: A developer added an NSG rule allowing HTTPS (port 443) from the internet to a VM, but connections still time out. What would you check?
A: I'd start with Network Watcher's IP flow verify for inbound TCP 443 from the client's source address, because it tells me which rule decides. Then I'd check Effective security rules on the network interface, since traffic has to pass both the subnet NSG and the NIC NSG, and a higher-priority deny rule could override my allow. If the NSG is fine, I'd check the path: whether there's a public IP, a route table or firewall in between, and then the VM itself, meaning whether the OS firewall allows 443 and whether a service is listening on it
