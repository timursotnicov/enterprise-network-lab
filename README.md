# Three-site Cisco network lab

I built a network for a headquarters and two branches as my final project at ITQ in December 2026. The lab uses four Cisco IOS routers, six enterprise switches and one Layer 3 switch acting as the ISP.

**Start here** · [Router configuration](configs/HQ-Router-1.ios) · [Distribution switch](configs/HQ-DST-1.ios) · [Ansible playbook](automation/loopbacks.yml) · [Recorded checks](verification.md)

## How traffic crosses the WAN

```mermaid
flowchart LR
  B1["Branch 1 router"] ---|"10.0.1.0/30"| H1["HQ router 1"]
  H1 ---|"10.0.3.0/30"| H2["HQ router 2"]
  H2 ---|"10.0.2.0/30"| B2["Branch 2 router"]
```

Each line is a GRE tunnel protected by IPsec. The [ISP switch](configs/ISP.ios) provides four routed links. Each router uses a default route toward the ISP to reach its tunnel peers. OSPF runs in area 0 across the tunnels, with passive LAN interfaces. This keeps the enterprise routing adjacencies off the provider network.

**Design limit** · Each branch has a single tunnel. Gateway redundancy at HQ cannot keep a branch connected if its only tunnel fails.

## Inside headquarters

| Segment | Gateway | Preferred HSRP router | Preferred PVST+ root |
|---|---|---|---|
| VLAN 10 · Users | 10.0.10.254 | HQ-Router-1 | HQ-DST-1 |
| VLAN 20 · IT | 10.0.20.254 | HQ-Router-2 | HQ-DST-2 |

I aligned the spanning-tree root with the preferred gateway for each VLAN. The two distribution switches bundle Ethernet0/1 and Ethernet0/2 into Port-channel1 using LACP.

On the preferred router, loss of the tracked WAN interface lowers HSRP priority from 110 to 80. The peer has priority 90 and can take over. This tracks local link state only. A remote failure can leave the local interface up.

The HQ routers serve separate DHCP address ranges. VLAN 99 is native on trunks and VLAN 999 isolates unused ports.

## What the files contain

- [Device excerpts](configs/) preserve selected routing, switching and addressing commands from all 11 lab devices. Authentication, full IPsec definitions and other operational settings are omitted. These are study excerpts, not complete configurations.
- [Loopback automation](automation/loopbacks.yml) adapts my original playbook with fully qualified module names. The [example inventory](automation/inventory.example.ini) maps each router's IT address to a unique /32.
- [Verification notes](verification.md) summarize the original lab outputs. The published example has not been run against live routers.

## Using the automation in an isolated lab

Install Ansible with the cisco.ios and ansible.netcommon collections. From a management host with SSH access, copy the example inventory outside this repository and replace the addresses with your own lab values. Supply a privileged lab account at runtime.

```sh
ansible-playbook -i ../lab.ini automation/loopbacks.yml --syntax-check
ansible-playbook -i ../lab.ini automation/loopbacks.yml -u LAB_ADMIN --ask-pass --check --diff
```

Review the proposed changes before removing the check and diff options. A live run changes Loopback1 and may save other pending changes in the running configuration. Compare the displayed addresses and interface states against the inventory.
