# IOS XR and Nexus Change Rehearsal: Paste the Running Configs, Test the Change Before the Window

Paste the running configs of your IOS XR core and your Nexus data center edge, name the change on the ticket in plain words, and NetPilot builds the network on real IOS XR and NX-OS, runs your checks, applies the change, runs the same checks again and tells you whether it is safe for the window.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=We%20are%20a%20regional%20provider.%20Here%20are%20the%20running%20configs%20of%20three%20IOS%20XR%20routers%20in%20our%20core%20and%20the%20Nexus%20switch%20at%20our%20data%20center%20edge%2C%20with%20a%20server%20host%20behind%20the%20Nexus%20%28h1%2C%20172.20.10.10%2F24%29%20and%20a%20service%20host%20behind%20xr3%20%28h2%2C%20198.51.100.10%2F24%29.%20Build%20a%20lab%20of%20this%20network%20on%20real%20IOS%20XR%20and%20NX-OS%20from%20these%20configs.%0A%0A%28paste%20the%20running%20configs%20here%29%0A%0AThen%20validate%20change%20CHG-4412%20before%20Saturday%27s%20window%3A%20the%20xr1%20to%20xr3%20link%20goes%20into%20fiber%20maintenance%2C%20so%20raise%20its%20IS-IS%20metric%20to%201000%20on%20both%20ends%20to%20drain%20it%2C%20move%20the%20Nexus%27s%20preferred%20uplink%20from%20xr1%20to%20xr2%2C%20and%20tighten%20the%20TO-DC%20route%20policy%20on%20xr1%20and%20xr2%20so%20they%20send%20the%20data%20center%20only%20198.51.100.0%2F24.%20Run%20the%20pre-checks%20first%20%28the%20IS-IS%20adjacencies%2C%20every%20BGP%20session%2C%20what%20nx1%20receives%20and%20which%20uplink%20it%20prefers%2C%20the%20traceroute%20from%20h1%20to%20h2%20and%20back%2C%20h1%20pinging%20h2%29%2C%20apply%20the%20change%2C%20run%20the%20same%20checks%20again%20and%20tell%20me%20if%20it%20is%20safe%20for%20the%20window.) and paste the configs where it says so, or paste all three parts in order: the first paragraph, the configs block, the last paragraph.

> We are a regional provider. Here are the running configs of three IOS XR routers in our core and the Nexus switch at our data center edge, with a server host behind the Nexus (h1, 172.20.10.10/24) and a service host behind xr3 (h2, 198.51.100.10/24). Build a lab of this network on real IOS XR and NX-OS from these configs.

<details>
<summary>The configs block: three IOS XR routers and the Nexus, as pasted on the run</summary>

```
! ===== xr1 (IOS XR, PE) =====
hostname xr1
interface Loopback0
 ipv4 address 10.255.0.1 255.255.255.255
!
interface GigabitEthernet0/0/0/0
 description core to xr2
 ipv4 address 10.0.12.0 255.255.255.254
!
interface GigabitEthernet0/0/0/1
 description core to xr3 (fiber span F-17)
 ipv4 address 10.0.13.0 255.255.255.254
!
interface GigabitEthernet0/0/0/2
 description dc edge nx1
 ipv4 address 10.1.1.0 255.255.255.254
!
route-policy PASS
  pass
end-policy
!
route-policy TO-DC
  pass
end-policy
!
router isis CORE
 is-type level-2-only
 net 49.0001.0102.5500.0001.00
 address-family ipv4 unicast
  metric-style wide
 !
 interface Loopback0
  passive
  address-family ipv4 unicast
 !
 interface GigabitEthernet0/0/0/0
  point-to-point
  address-family ipv4 unicast
   metric 10
 !
 interface GigabitEthernet0/0/0/1
  point-to-point
  address-family ipv4 unicast
   metric 10
!
router bgp 65100
 bgp router-id 10.255.0.1
 address-family ipv4 unicast
 !
 neighbor 10.255.0.2
  remote-as 65100
  update-source Loopback0
  address-family ipv4 unicast
   next-hop-self
 !
 neighbor 10.255.0.3
  remote-as 65100
  update-source Loopback0
  address-family ipv4 unicast
   next-hop-self
 !
 neighbor 10.1.1.1
  remote-as 65200
  description nx1
  address-family ipv4 unicast
   route-policy PASS in
   route-policy TO-DC out

! ===== xr2 (IOS XR, PE) =====
hostname xr2
interface Loopback0
 ipv4 address 10.255.0.2 255.255.255.255
!
interface GigabitEthernet0/0/0/0
 description core to xr1
 ipv4 address 10.0.12.1 255.255.255.254
!
interface GigabitEthernet0/0/0/1
 description core to xr3
 ipv4 address 10.0.23.0 255.255.255.254
!
interface GigabitEthernet0/0/0/2
 description dc edge nx1
 ipv4 address 10.1.2.0 255.255.255.254
!
route-policy PASS
  pass
end-policy
!
route-policy TO-DC
  pass
end-policy
!
router isis CORE
 is-type level-2-only
 net 49.0001.0102.5500.0002.00
 address-family ipv4 unicast
  metric-style wide
 !
 interface Loopback0
  passive
  address-family ipv4 unicast
 !
 interface GigabitEthernet0/0/0/0
  point-to-point
  address-family ipv4 unicast
   metric 10
 !
 interface GigabitEthernet0/0/0/1
  point-to-point
  address-family ipv4 unicast
   metric 10
!
router bgp 65100
 bgp router-id 10.255.0.2
 address-family ipv4 unicast
 !
 neighbor 10.255.0.1
  remote-as 65100
  update-source Loopback0
  address-family ipv4 unicast
   next-hop-self
 !
 neighbor 10.255.0.3
  remote-as 65100
  update-source Loopback0
  address-family ipv4 unicast
   next-hop-self
 !
 neighbor 10.1.2.1
  remote-as 65200
  description nx1
  address-family ipv4 unicast
   route-policy PASS in
   route-policy TO-DC out

! ===== xr3 (IOS XR, service PE) =====
hostname xr3
interface Loopback0
 ipv4 address 10.255.0.3 255.255.255.255
!
interface GigabitEthernet0/0/0/0
 description core to xr2
 ipv4 address 10.0.23.1 255.255.255.254
!
interface GigabitEthernet0/0/0/1
 description core to xr1 (fiber span F-17)
 ipv4 address 10.0.13.1 255.255.255.254
!
interface GigabitEthernet0/0/0/2
 description service lan
 ipv4 address 198.51.100.1 255.255.255.0
!
router isis CORE
 is-type level-2-only
 net 49.0001.0102.5500.0003.00
 address-family ipv4 unicast
  metric-style wide
 !
 interface Loopback0
  passive
  address-family ipv4 unicast
 !
 interface GigabitEthernet0/0/0/0
  point-to-point
  address-family ipv4 unicast
   metric 10
 !
 interface GigabitEthernet0/0/0/1
  point-to-point
  address-family ipv4 unicast
   metric 10
!
router bgp 65100
 bgp router-id 10.255.0.3
 address-family ipv4 unicast
  network 198.51.100.0/24
 !
 neighbor 10.255.0.1
  remote-as 65100
  update-source Loopback0
  address-family ipv4 unicast
   next-hop-self
 !
 neighbor 10.255.0.2
  remote-as 65100
  update-source Loopback0
  address-family ipv4 unicast
   next-hop-self

! ===== nx1 (NX-OS, DC edge) =====
hostname nx1
feature bgp
feature interface-vlan
vlan 10
  name dc-servers
interface Vlan10
  no shutdown
  ip address 172.20.10.1/24
interface Ethernet1/1
  description uplink xr1
  no switchport
  ip address 10.1.1.1/31
  no shutdown
interface Ethernet1/2
  description uplink xr2
  no switchport
  ip address 10.1.2.1/31
  no shutdown
interface Ethernet1/3
  description h1
  switchport
  switchport access vlan 10
  no shutdown
ip prefix-list DC-AGG seq 5 permit 172.20.0.0/16
route-map PREFER-XR1 permit 10
  set local-preference 200
route-map DC-OUT permit 10
  match ip address prefix-list DC-AGG
router bgp 65200
  router-id 10.255.1.1
  address-family ipv4 unicast
    network 172.20.10.0/24
    aggregate-address 172.20.0.0/16 summary-only
  neighbor 10.1.1.0
    remote-as 65100
    description xr1
    address-family ipv4 unicast
      route-map PREFER-XR1 in
      route-map DC-OUT out
  neighbor 10.1.2.0
    remote-as 65100
    description xr2
    address-family ipv4 unicast
      route-map DC-OUT out
```

</details>

> Then validate change CHG-4412 before Saturday's window: the xr1 to xr3 link goes into fiber maintenance, so raise its IS-IS metric to 1000 on both ends to drain it, move the Nexus's preferred uplink from xr1 to xr2, and tighten the TO-DC route policy on xr1 and xr2 so they send the data center only 198.51.100.0/24. Run the pre-checks first (the IS-IS adjacencies, every BGP session, what nx1 receives and which uplink it prefers, the traceroute from h1 to h2 and back, h1 pinging h2), apply the change, run the same checks again and tell me if it is safe for the window.

Swap in your own: your running configs, your change and your checks, in plain words. The prompt gives no lab design. The agent reads the configs, builds the lab from them and tells you anything it had to add.

## What You'll Build

![xr1, xr2 and xr3 (Cisco IOS XR, XRd, AS 65100) form an IS-IS core: xr1 to xr2 on 10.0.12.0/31, xr2 to xr3 on 10.0.23.0/31 and xr1 to xr3 on fiber span F-17, 10.0.13.0/31. nx1 (Cisco NX-OS, Nexus 9000v, AS 65200) is the DC edge with eBGP to xr1 on 10.1.1.0/31 and to xr2 on 10.1.2.0/31. h1 (172.20.10.10) sits behind nx1, h2 (198.51.100.10) behind xr3](images/ios-xr-nexus-change-rehearsal.png)

- 6 nodes: three IOS XR routers, a Nexus switch at the data center edge, a server host and a service host
- An IS-IS level 2 core with iBGP between the loopbacks, eBGP from the Nexus to two of the routers
- The change: an IS-IS metric drain on a core link, the Nexus's preferred uplink moved from one router to the other, and a tighter IOS XR route policy toward the data center
- The same checks before and after: the IS-IS adjacencies, every BGP session, what the Nexus receives and which uplink it prefers, the traceroute both ways and host to host

## What Came Back

On our recorded run, 2026-12-13, one prompt and one turn:

- The lab came up on IOS XR (XRd 26.2.1) and NX-OS (Nexus 9000v 10.3(10)M) with every section of the pasted configs on all four devices.
- 6 of 6 checks passed before the change and the same 6 after, with no IS-IS or BGP reset. The traceroute from h1 to h2 left span F-17 and went through xr2, both ways.
- h1 pinged h2 5 times a second through the whole change: 0 of 1,500 lost.
- The catch for the runbook: NX-OS applied the new route-map late. The xr2 path still read local preference 100 three seconds after the soft clear, and 200 at about 29 seconds. So the order is add PREFER-XR2, check for 200, then remove PREFER-XR1.
- To prove the new route policy drops something, the agent added a test prefix on xr3 for the lab, showed the Nexus lose it after the change, and removed it.
- The production check before the window: the new TO-DC sends exactly 198.51.100.0/24, so anything else xr1 and xr2 send the data center today is withdrawn. Run `show bgp ipv4 unicast advertised neighbor 10.1.1.1 summary` in production first.
- The verdict: go for Saturday's window, with the two runbook notes and the production check, and the final config lines for the change ticket.

Every result is a show command you can run yourself on the device.

## Run It Yourself

The topology, the startup configs before and after the change, and the change in three steps are the [public lab](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/provider-core-xr-nexus-chg-4412). Deploy it with containerlab on your own Linux host.

## Concepts Demonstrated

- Change validation: the same checks before and after a change, on each operating system's own CLI, with traffic running through it
- An IS-IS metric drain that moves traffic off a link while the adjacency stays up
- Moving a BGP exit with local preference on NX-OS, and the order that keeps a path preferred the whole time
- A tighter IOS XR route policy with a prefix-set, and the production check that shows what it will withdraw

## Vendors Used

- Cisco XRd 26.2.1 (IOS XR, the three core routers), your own image, uploaded once to your lab VM
- Cisco Nexus 9000v 10.3(10)M (NX-OS, the DC edge), your own image, uploaded once to your lab VM
- Linux hosts (network-multitool), a public image

## Difficulty

⭐⭐⭐ Advanced

## Variations to Try

- "Remove the drain after the window, run the same checks and show the traffic back on F-17"
- "Shut F-17 on both ends during the window and show what xr3 depends on"
- "Swap the order on nx1: remove PREFER-XR1 first, then add PREFER-XR2, and show what the Nexus prefers in between"
- "Add a default route on xr1 toward the DC and show the new TO-DC withdraw it"

## Related Resources

- [Run it yourself: the provider core and DC edge lab on IOS XR and NX-OS](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/provider-core-xr-nexus-chg-4412)
- [Network change and design validation with NetPilot](https://www.netpilot.io/network-change-validation)
- [Juniper Provider Change Rehearsal: a Junos Edge and an Arista Fabric](juniper-provider-change-rehearsal.md)
- [SRv6 Core Design Check: Cisco XRd and Juniper vJunos PEs over a Nokia Core](srv6-core-design-check.md)
- [containerlab: the Cisco XRd kind](https://containerlab.dev/manual/kinds/xrd/) and [the Nexus 9000v kind](https://containerlab.dev/manual/kinds/vr-n9kv/)
- [IS-IS extensions for traffic engineering, the wide metrics (RFC 5305)](https://www.rfc-editor.org/rfc/rfc5305)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=We%20are%20a%20regional%20provider.%20Here%20are%20the%20running%20configs%20of%20three%20IOS%20XR%20routers%20in%20our%20core%20and%20the%20Nexus%20switch%20at%20our%20data%20center%20edge%2C%20with%20a%20server%20host%20behind%20the%20Nexus%20%28h1%2C%20172.20.10.10%2F24%29%20and%20a%20service%20host%20behind%20xr3%20%28h2%2C%20198.51.100.10%2F24%29.%20Build%20a%20lab%20of%20this%20network%20on%20real%20IOS%20XR%20and%20NX-OS%20from%20these%20configs.%0A%0A%28paste%20the%20running%20configs%20here%29%0A%0AThen%20validate%20change%20CHG-4412%20before%20Saturday%27s%20window%3A%20the%20xr1%20to%20xr3%20link%20goes%20into%20fiber%20maintenance%2C%20so%20raise%20its%20IS-IS%20metric%20to%201000%20on%20both%20ends%20to%20drain%20it%2C%20move%20the%20Nexus%27s%20preferred%20uplink%20from%20xr1%20to%20xr2%2C%20and%20tighten%20the%20TO-DC%20route%20policy%20on%20xr1%20and%20xr2%20so%20they%20send%20the%20data%20center%20only%20198.51.100.0%2F24.%20Run%20the%20pre-checks%20first%20%28the%20IS-IS%20adjacencies%2C%20every%20BGP%20session%2C%20what%20nx1%20receives%20and%20which%20uplink%20it%20prefers%2C%20the%20traceroute%20from%20h1%20to%20h2%20and%20back%2C%20h1%20pinging%20h2%29%2C%20apply%20the%20change%2C%20run%20the%20same%20checks%20again%20and%20tell%20me%20if%20it%20is%20safe%20for%20the%20window.)
