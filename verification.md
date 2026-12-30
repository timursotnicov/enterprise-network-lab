# Original lab results

Selected observations from my December 2026 ITQ lab presentation. These checks show the recorded state at the time of the exercise.

| Question | IOS command | Observed result |
|---|---|---|
| Did OSPF form across the tunnels? | `show ip ospf neighbor` | HQ-Router-1 saw 2.2.2.2 on Tunnel1 and 1.1.1.2 on Tunnel2, both FULL. |
| Was the branch LAN learned? | `show ip route ospf` | HQ-Router-1 learned 192.168.10.0/24 via 10.0.1.2. |
| Did IPsec carry traffic? | `show crypto ipsec sa` | HQ-Router-1 recorded 117 encrypted and 112 decrypted packets. |
| Which router owned each gateway? | `show standby brief` | HQ-Router-1 was active for VLAN 10 and HQ-Router-2 for VLAN 20. |
| Did LACP bundle both ports? | `show etherchannel summary` | Po1 showed SU and both member ports showed P. |

The HSRP output confirms gateway roles. It does not measure failover time or packet loss during an outage.

## Ansible verification

The recorded run returned **ok=3, changed=0, unreachable=0, failed=0** on each router. The existing configurations matched the requested addresses. I also checked the output of `show ip interface brief` for Loopback1.

| Router | Address | Interface / protocol |
|---|---|---|
| HQ-Router-1 | 10.1.0.1 | up / up |
| HQ-Router-2 | 10.1.1.1 | up / up |
| Branch-1-Router | 10.2.0.1 | up / up |
| Branch-2-Router | 10.3.0.1 | up / up |
