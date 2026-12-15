# Reproduce a BGP Fault From Your Configs on Cisco IOS and Arista EOS, Then Prove the Fix

Paste the running configs of the routers involved, say what your users see, and get the same network on real Cisco IOS and Arista EOS with the fault found on the CLI, before anyone touches production.

## The Prompt
Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=Since%20Friday%27s%20branch%20cutover%2C%20users%20on%20our%20first%20floor%20reach%20the%20branch%20file%20server%20and%20users%20on%20the%20second%20floor%20cannot.%20Every%20BGP%20session%20is%20up.%20Here%20are%20the%20configs%20of%20our%20two%20Cisco%20routers%20at%20HQ%20and%20the%20Arista%20router%20at%20the%20branch.%20h1%20%2810.10.1.10%2F24%29%20is%20a%20first-floor%20PC%20behind%20r1%2C%20h2%20%2810.10.2.10%2F24%29%20a%20second-floor%20PC%20behind%20r2%2C%20and%20h3%20%2810.20.30.10%2F24%29%20the%20file%20server%20behind%20br1.%20Build%20a%20lab%20of%20this%20network%20on%20real%20Cisco%20IOS%20and%20Arista%20EOS%20from%20these%20configs.%0A%0A%0A%21%20%3D%3D%3D%3D%3D%20r1%20%28Cisco%20IOS%2C%20HQ%20edge%29%20%3D%3D%3D%3D%3D%0Ahostname%20r1%0Ainterface%20Loopback0%0A%20ip%20address%2010.255.10.1%20255.255.255.255%0A%21%0Ainterface%20Ethernet0%2F1%0A%20description%20branch%20circuit%20to%20br1%0A%20ip%20address%2010.0.0.1%20255.255.255.252%0A%20no%20shutdown%0A%21%0Ainterface%20Ethernet0%2F2%0A%20description%20core%20to%20r2%0A%20ip%20address%2010.10.12.1%20255.255.255.252%0A%20no%20shutdown%0A%21%0Ainterface%20Ethernet0%2F3%0A%20description%20users%20floor%201%0A%20ip%20address%2010.10.1.1%20255.255.255.0%0A%20no%20shutdown%0A%21%0Arouter%20ospf%201%0A%20router-id%2010.255.10.1%0A%20network%2010.255.10.1%200.0.0.0%20area%200%0A%20network%2010.10.12.0%200.0.0.3%20area%200%0A%20network%2010.10.1.0%200.0.0.255%20area%200%0A%21%0Arouter%20bgp%2065010%0A%20bgp%20router-id%2010.255.10.1%0A%20bgp%20log-neighbor-changes%0A%20neighbor%2010.0.0.2%20remote-as%2065020%0A%20neighbor%2010.0.0.2%20description%20branch%20br1%0A%20neighbor%2010.255.10.2%20remote-as%2065010%0A%20neighbor%2010.255.10.2%20update-source%20Loopback0%0A%20%21%0A%20address-family%20ipv4%0A%20%20network%2010.10.1.0%20mask%20255.255.255.0%0A%20%20network%2010.10.2.0%20mask%20255.255.255.0%0A%20%20neighbor%2010.0.0.2%20activate%0A%20%20neighbor%2010.255.10.2%20activate%0A%20exit-address-family%0A%21%0Aend%0A%0A%21%20%3D%3D%3D%3D%3D%20r2%20%28Cisco%20IOS%2C%20HQ%20core%29%20%3D%3D%3D%3D%3D%0Ahostname%20r2%0Ainterface%20Loopback0%0A%20ip%20address%2010.255.10.2%20255.255.255.255%0A%21%0Ainterface%20Ethernet0%2F1%0A%20description%20core%20to%20r1%0A%20ip%20address%2010.10.12.2%20255.255.255.252%0A%20no%20shutdown%0A%21%0Ainterface%20Ethernet0%2F2%0A%20description%20users%20floor%202%0A%20ip%20address%2010.10.2.1%20255.255.255.0%0A%20no%20shutdown%0A%21%0Arouter%20ospf%201%0A%20router-id%2010.255.10.2%0A%20network%2010.255.10.2%200.0.0.0%20area%200%0A%20network%2010.10.12.0%200.0.0.3%20area%200%0A%20network%2010.10.2.0%200.0.0.255%20area%200%0A%21%0Arouter%20bgp%2065010%0A%20bgp%20router-id%2010.255.10.2%0A%20bgp%20log-neighbor-changes%0A%20neighbor%2010.255.10.1%20remote-as%2065010%0A%20neighbor%2010.255.10.1%20update-source%20Loopback0%0A%20%21%0A%20address-family%20ipv4%0A%20%20neighbor%2010.255.10.1%20activate%0A%20exit-address-family%0A%21%0Aend%0A%0A%21%20%3D%3D%3D%3D%3D%20br1%20%28Arista%20EOS%2C%20branch%20router%29%20%3D%3D%3D%3D%3D%0Ahostname%20br1%0Aip%20routing%0A%21%0Ainterface%20Loopback0%0A%20%20%20ip%20address%2010.255.20.1%2F32%0A%21%0Ainterface%20Ethernet1%0A%20%20%20description%20hq%20circuit%20to%20r1%0A%20%20%20no%20switchport%0A%20%20%20ip%20address%2010.0.0.2%2F30%0A%21%0Ainterface%20Ethernet2%0A%20%20%20description%20branch%20servers%0A%20%20%20no%20switchport%0A%20%20%20ip%20address%2010.20.30.1%2F24%0A%21%0Arouter%20bgp%2065020%0A%20%20%20router-id%2010.255.20.1%0A%20%20%20neighbor%2010.0.0.1%20remote-as%2065010%0A%20%20%20neighbor%2010.0.0.1%20description%20hq%20r1%0A%20%20%20network%2010.20.30.0%2F24%0A%21%0Aend%0A%0A%0AReproduce%20what%20our%20users%20see%2C%20find%20the%20fault%20on%20the%20CLI%20and%20tell%20me%20which%20line%20causes%20it.%20Do%20not%20change%20anything%20yet.), or paste it in three parts: the first paragraph, the configs block, then the last paragraph.

> Since Friday's branch cutover, users on our first floor reach the branch file server and users on the second floor cannot. Every BGP session is up. Here are the configs of our two Cisco routers at HQ and the Arista router at the branch. h1 (10.10.1.10/24) is a first-floor PC behind r1, h2 (10.10.2.10/24) a second-floor PC behind r2, and h3 (10.20.30.10/24) the file server behind br1. Build a lab of this network on real Cisco IOS and Arista EOS from these configs.

```
! ===== r1 (Cisco IOS, HQ edge) =====
hostname r1
interface Loopback0
 ip address 10.255.10.1 255.255.255.255
!
interface Ethernet0/1
 description branch circuit to br1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
!
interface Ethernet0/2
 description core to r2
 ip address 10.10.12.1 255.255.255.252
 no shutdown
!
interface Ethernet0/3
 description users floor 1
 ip address 10.10.1.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 10.255.10.1
 network 10.255.10.1 0.0.0.0 area 0
 network 10.10.12.0 0.0.0.3 area 0
 network 10.10.1.0 0.0.0.255 area 0
!
router bgp 65010
 bgp router-id 10.255.10.1
 bgp log-neighbor-changes
 neighbor 10.0.0.2 remote-as 65020
 neighbor 10.0.0.2 description branch br1
 neighbor 10.255.10.2 remote-as 65010
 neighbor 10.255.10.2 update-source Loopback0
 !
 address-family ipv4
  network 10.10.1.0 mask 255.255.255.0
  network 10.10.2.0 mask 255.255.255.0
  neighbor 10.0.0.2 activate
  neighbor 10.255.10.2 activate
 exit-address-family
!
end

! ===== r2 (Cisco IOS, HQ core) =====
hostname r2
interface Loopback0
 ip address 10.255.10.2 255.255.255.255
!
interface Ethernet0/1
 description core to r1
 ip address 10.10.12.2 255.255.255.252
 no shutdown
!
interface Ethernet0/2
 description users floor 2
 ip address 10.10.2.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 10.255.10.2
 network 10.255.10.2 0.0.0.0 area 0
 network 10.10.12.0 0.0.0.3 area 0
 network 10.10.2.0 0.0.0.255 area 0
!
router bgp 65010
 bgp router-id 10.255.10.2
 bgp log-neighbor-changes
 neighbor 10.255.10.1 remote-as 65010
 neighbor 10.255.10.1 update-source Loopback0
 !
 address-family ipv4
  neighbor 10.255.10.1 activate
 exit-address-family
!
end

! ===== br1 (Arista EOS, branch router) =====
hostname br1
ip routing
!
interface Loopback0
   ip address 10.255.20.1/32
!
interface Ethernet1
   description hq circuit to r1
   no switchport
   ip address 10.0.0.2/30
!
interface Ethernet2
   description branch servers
   no switchport
   ip address 10.20.30.1/24
!
router bgp 65020
   router-id 10.255.20.1
   neighbor 10.0.0.1 remote-as 65010
   neighbor 10.0.0.1 description hq r1
   network 10.20.30.0/24
!
end
```

> Reproduce what our users see, find the fault on the CLI and tell me which line causes it. Do not change anything yet.

When the answer names the line, the second prompt applies the fix and proves it:

> Apply the fix, run the same checks again from both floors, and give me the config lines for the change ticket.

The network and its addresses are made up and the fault was written into the configs on purpose: the prompt gives only the symptom, so the diagnosis is the agent's own. Swap in your own configs and your own symptom.

## What You'll Build
![h1 (floor 1 PC) under r1 (Cisco IOS, HQ edge) and h2 (floor 2 PC) under r2 (Cisco IOS, HQ core). r1 and r2 run OSPF and internal BGP inside headquarters. r1 links to br1 (Arista EOS, branch) over eBGP on the new branch circuit, and h3 (the file server) sits behind br1](images/reproduce-fault-from-configs.png)

- Two Cisco IOS routers at headquarters (r1, r2), one Arista EOS router at the branch (br1) and three Linux hosts
- OSPF and internal BGP inside headquarters, eBGP from AS 65010 to the branch in AS 65020
- The fault as your users see it: floor 1 reaches the file server, floor 2 does not, every BGP session up
- The diagnosis with the CLI output that proves it, then the fix, the same checks from both floors and the config lines for the change ticket

## What Came Back

On a recorded run the first prompt built the network from the pasted configs and found the fault on the first try, without changing anything. h1 reached the file server 5 of 5, h2 0 of 5, both BGP sessions up. On r2, `show ip bgp 10.20.30.0` read `Paths: (1 available, no best path)` and `10.0.0.2 (inaccessible)`, and `show ip route 10.20.30.10` answered `% Subnet not in table`. The cause: r1 has no `neighbor 10.255.10.2 next-hop-self`, and the branch circuit 10.0.0.0/30 is not in OSPF, so r2 cannot reach the next hop.

The second prompt applied the line with a soft refresh and ran the checks again: 6 passed, 0 failed, h2 to the file server 5 of 5, the replies back to both floors 5 of 5, and the internal BGP session never reset. It returned the ticket lines and the rollback, and noted that a ping proves the path, not the file service itself.

## Concepts Demonstrated

- A route in the BGP table is not a route in the routing table: BGP installs a path only when its next hop resolves
- iBGP keeps the eBGP next hop by default, so the edge router sets `next-hop-self` or the IGP carries the external link
- A fault that shows from one part of the network only, with every session Established
- Reproducing a fault from the configs and the symptom, then proving the fix with the same checks before and after

## Vendors Used

- Cisco IOL 17.12.1 (bring your own image, uploaded once)
- Arista cEOS 4.36.1F (bring your own image, uploaded once)
- Linux hosts

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Fix it the other way: put the branch circuit into OSPF on r1 as passive, and prove it from both floors"
- "Add a second branch on Juniper and check that both branches reach headquarters"
- "Write the change ticket for this fix with the pre-checks, the post-checks and the rollback"
- Paste your own routers' configs and your own symptom

## Related Resources

- [Run it yourself: the lab files and the fix](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/bgp-next-hop-branch-fault)
- [The tutorial: BGP troubleshooting, rebuild the broken network and prove the fix](https://www.netpilot.io/blog/bgp-troubleshooting-reproduce-the-fault)
- [Reproduce a BGP issue before you open the vendor case](https://www.netpilot.io/solutions/reproduce-bgp-issue-vendor-case)
- [Watch the run: Cisco BGP Is Up, but Half the Office Can't Reach the Branch](https://www.youtube.com/watch?v=AItJFVLxD3E)
- [Network Engineer Interview Lab: 3 OSPF and BGP Faults on Real Cisco IOS](network-engineer-interview-lab.md)
- [Cisco IOS OSPF MTU Mismatch Lab: Neighbors Stuck in EXSTART](cisco-ios-ospf-mtu-mismatch.md)
- [RFC 4271, BGP-4, section 9.1.2 on next-hop resolution](https://www.rfc-editor.org/rfc/rfc4271#section-9.1.2)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=Since%20Friday%27s%20branch%20cutover%2C%20users%20on%20our%20first%20floor%20reach%20the%20branch%20file%20server%20and%20users%20on%20the%20second%20floor%20cannot.%20Every%20BGP%20session%20is%20up.%20Here%20are%20the%20configs%20of%20our%20two%20Cisco%20routers%20at%20HQ%20and%20the%20Arista%20router%20at%20the%20branch.%20h1%20%2810.10.1.10%2F24%29%20is%20a%20first-floor%20PC%20behind%20r1%2C%20h2%20%2810.10.2.10%2F24%29%20a%20second-floor%20PC%20behind%20r2%2C%20and%20h3%20%2810.20.30.10%2F24%29%20the%20file%20server%20behind%20br1.%20Build%20a%20lab%20of%20this%20network%20on%20real%20Cisco%20IOS%20and%20Arista%20EOS%20from%20these%20configs.%0A%0A%0A%21%20%3D%3D%3D%3D%3D%20r1%20%28Cisco%20IOS%2C%20HQ%20edge%29%20%3D%3D%3D%3D%3D%0Ahostname%20r1%0Ainterface%20Loopback0%0A%20ip%20address%2010.255.10.1%20255.255.255.255%0A%21%0Ainterface%20Ethernet0%2F1%0A%20description%20branch%20circuit%20to%20br1%0A%20ip%20address%2010.0.0.1%20255.255.255.252%0A%20no%20shutdown%0A%21%0Ainterface%20Ethernet0%2F2%0A%20description%20core%20to%20r2%0A%20ip%20address%2010.10.12.1%20255.255.255.252%0A%20no%20shutdown%0A%21%0Ainterface%20Ethernet0%2F3%0A%20description%20users%20floor%201%0A%20ip%20address%2010.10.1.1%20255.255.255.0%0A%20no%20shutdown%0A%21%0Arouter%20ospf%201%0A%20router-id%2010.255.10.1%0A%20network%2010.255.10.1%200.0.0.0%20area%200%0A%20network%2010.10.12.0%200.0.0.3%20area%200%0A%20network%2010.10.1.0%200.0.0.255%20area%200%0A%21%0Arouter%20bgp%2065010%0A%20bgp%20router-id%2010.255.10.1%0A%20bgp%20log-neighbor-changes%0A%20neighbor%2010.0.0.2%20remote-as%2065020%0A%20neighbor%2010.0.0.2%20description%20branch%20br1%0A%20neighbor%2010.255.10.2%20remote-as%2065010%0A%20neighbor%2010.255.10.2%20update-source%20Loopback0%0A%20%21%0A%20address-family%20ipv4%0A%20%20network%2010.10.1.0%20mask%20255.255.255.0%0A%20%20network%2010.10.2.0%20mask%20255.255.255.0%0A%20%20neighbor%2010.0.0.2%20activate%0A%20%20neighbor%2010.255.10.2%20activate%0A%20exit-address-family%0A%21%0Aend%0A%0A%21%20%3D%3D%3D%3D%3D%20r2%20%28Cisco%20IOS%2C%20HQ%20core%29%20%3D%3D%3D%3D%3D%0Ahostname%20r2%0Ainterface%20Loopback0%0A%20ip%20address%2010.255.10.2%20255.255.255.255%0A%21%0Ainterface%20Ethernet0%2F1%0A%20description%20core%20to%20r1%0A%20ip%20address%2010.10.12.2%20255.255.255.252%0A%20no%20shutdown%0A%21%0Ainterface%20Ethernet0%2F2%0A%20description%20users%20floor%202%0A%20ip%20address%2010.10.2.1%20255.255.255.0%0A%20no%20shutdown%0A%21%0Arouter%20ospf%201%0A%20router-id%2010.255.10.2%0A%20network%2010.255.10.2%200.0.0.0%20area%200%0A%20network%2010.10.12.0%200.0.0.3%20area%200%0A%20network%2010.10.2.0%200.0.0.255%20area%200%0A%21%0Arouter%20bgp%2065010%0A%20bgp%20router-id%2010.255.10.2%0A%20bgp%20log-neighbor-changes%0A%20neighbor%2010.255.10.1%20remote-as%2065010%0A%20neighbor%2010.255.10.1%20update-source%20Loopback0%0A%20%21%0A%20address-family%20ipv4%0A%20%20neighbor%2010.255.10.1%20activate%0A%20exit-address-family%0A%21%0Aend%0A%0A%21%20%3D%3D%3D%3D%3D%20br1%20%28Arista%20EOS%2C%20branch%20router%29%20%3D%3D%3D%3D%3D%0Ahostname%20br1%0Aip%20routing%0A%21%0Ainterface%20Loopback0%0A%20%20%20ip%20address%2010.255.20.1%2F32%0A%21%0Ainterface%20Ethernet1%0A%20%20%20description%20hq%20circuit%20to%20r1%0A%20%20%20no%20switchport%0A%20%20%20ip%20address%2010.0.0.2%2F30%0A%21%0Ainterface%20Ethernet2%0A%20%20%20description%20branch%20servers%0A%20%20%20no%20switchport%0A%20%20%20ip%20address%2010.20.30.1%2F24%0A%21%0Arouter%20bgp%2065020%0A%20%20%20router-id%2010.255.20.1%0A%20%20%20neighbor%2010.0.0.1%20remote-as%2065010%0A%20%20%20neighbor%2010.0.0.1%20description%20hq%20r1%0A%20%20%20network%2010.20.30.0%2F24%0A%21%0Aend%0A%0A%0AReproduce%20what%20our%20users%20see%2C%20find%20the%20fault%20on%20the%20CLI%20and%20tell%20me%20which%20line%20causes%20it.%20Do%20not%20change%20anything%20yet.)
