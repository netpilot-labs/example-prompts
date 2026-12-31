# Cisco Catalyst to Nexus Core Migration: The Cutover and the Rollback, Timed

Two old Catalyst core switches out, two Nexus switches in, and the traffic moved across one step at a time with pings running. Then all of it moved back, because the way back is the part nobody has timed when the window opens.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=Next%20month%20we%20replace%20our%20two%20old%20Cisco%20Catalyst%20core%20switches%20with%20two%20Cisco%20Nexus%20switches.%20Today%20CORE1%20and%20CORE2%20run%20HSRP%20gateways%20for%20the%20users%20in%20VLAN%2010%20and%20the%20servers%20in%20VLAN%2020%2C%20two%20access%20switches%20each%20have%20a%20trunk%20to%20both%20cores%2C%20and%20OSPF%20runs%20up%20to%20a%20WAN%20router.%20Build%20this%20network%20with%20the%20new%20Nexus%20pair%2C%20NX1%20and%20NX2%2C%20already%20cabled%20in%20beside%20the%20old%20core.%20Put%20a%20host%20in%20each%20VLAN%20and%20one%20behind%20the%20WAN%20router.%0A%0ACheck%20that%20everything%20works%20on%20the%20old%20core%20first.%20Then%20move%20the%20live%20traffic%20over%20to%20the%20Nexus%20pair%20one%20step%20at%20a%20time%2C%20with%20pings%20running%20the%20whole%20time%20between%20the%20users%2C%20the%20servers%20and%20the%20WAN%20host.%20When%20everything%20runs%20on%20the%20Nexus%20pair%2C%20move%20it%20all%20back%20to%20the%20Catalyst%20pair%20with%20the%20pings%20still%20running.%0A%0ATime%20the%20move%20and%20the%20way%20back%2C%20and%20tell%20me%20how%20much%20traffic%20each%20step%20lost.%20Finish%20with%20the%20same%20checks%20before%20the%20move%2C%20after%20the%20move%20and%20after%20the%20way%20back%2C%20the%20order%20of%20steps%20to%20use%2C%20and%20whether%20we%20are%20ready%20for%20the%20change%20window%2E), or paste it:

> Next month we replace our two old Cisco Catalyst core switches with two Cisco Nexus switches. Today CORE1 and CORE2 run HSRP gateways for the users in VLAN 10 and the servers in VLAN 20, two access switches each have a trunk to both cores, and OSPF runs up to a WAN router. Build this network with the new Nexus pair, NX1 and NX2, already cabled in beside the old core. Put a host in each VLAN and one behind the WAN router.
>
> Check that everything works on the old core first. Then move the live traffic over to the Nexus pair one step at a time, with pings running the whole time between the users, the servers and the WAN host. When everything runs on the Nexus pair, move it all back to the Catalyst pair with the pings still running.
>
> Time the move and the way back, and tell me how much traffic each step lost. Finish with the same checks before the move, after the move and after the way back, the order of steps to use, and whether we are ready for the change window.

Swap in your own VLANs, gateways and uplinks, and keep the way back in.

## What You'll Build

![WAN router at the top with WANHOST (172.16.50.10). Old core: CORE1 and CORE2 (Cisco IOL-L2) with the HSRP gateways. New core beside it: NX1 and NX2 (Cisco Nexus 9000v). Access switches ACC1 and ACC2 have a trunk to all four. USER1 (VLAN 10, 10.10.10.10) and SRV1 (VLAN 20, 10.20.20.10)](images/catalyst-to-nexus-core-cutover-rollback.png)

- The old core: 2 Cisco IOL-L2 switches with HSRP gateways for VLAN 10 and VLAN 20, OSPF up to a WAN router
- The new core: 2 Cisco Nexus 9000v switches, already cabled to the access switches, the WAN router and the old core
- 2 access switches with a trunk to all four core switches, and a host in each VLAN and behind the WAN router
- Three pings that run through every step, and the same eight checks before the move, after it and after the way back

## What the Recorded Run Showed

One prompt, five pings a second on each path.

| Step over | Lost, longest gap |
|---|---|
| 1. Spanning tree root to the Nexus pair | 10 pings, 2.28 s |
| 2. WAN return path to the Nexus pair | 2 pings, 0.61 s |
| 3. VLAN 10 gateway to NX1 | 0 |
| 4. VLAN 20 gateway to NX2 | 0 |
| 5. Catalyst uplinks and access trunks shut | 0 |

The move took 2 minutes 17 seconds. The way back took 2 minutes 44 seconds and lost nothing that time. All eight checks passed after the move and again after the way back.

Then we repeated the last step of the way back, giving the spanning tree root to the old core, twelve times. Three of the twelve still had a VLAN down after a minute. The run had cleared the root priority on the Nexus pair before a better root was in place.

The order that fixed it: make the old core the better root first, then clear the two Nexus lines.

```
CORE1(config)# spanning-tree vlan 10,20 priority 0
NX1(config)# no spanning-tree vlan 10,20 priority
NX2(config)# no spanning-tree vlan 10,20 priority
```

For that to work, the Nexus pair takes the root with 4096 and 8192 on the way over, not 0 and 4096. We ran this order 24 times on four copies of the lab. It came back by itself every time: 17 tries lost one ping or none, and 7 lost 12 to 18, about 3 seconds. All of this is on lab images and has not been tested on hardware. If your run gives the root back the first way, ask for this order, and repeat the step before you write its number in the plan.

The run also said what to finish before the window: test the HSRP takeover on the real Nexus switches, because the lab image has no HSRP and the gateway address moved to the Nexus VLAN interface instead, and carry over the DHCP relay, access lists and tracking from the old VLAN interfaces.

## Concepts Demonstrated

- An order of steps for a core swap: spanning tree root, return path, one gateway at a time, then the old links
- Why the spanning tree root move is the step to announce, not the gateway move, and why the new root is made better before the old one is made worse
- A way back with its own waits: OSPF neighbors full, then HSRP active, before the next step
- The same checks at three points, so "it works" means the same thing each time

## Vendors Used

- Cisco IOS on IOL (WAN) and IOL-L2 (CORE1, CORE2, ACC1, ACC2)
- Cisco Nexus 9000v, NX-OS (NX1, NX2)
- Linux hosts (network-multitool)

## Difficulty

⭐⭐⭐ Advanced

## Variations to Try

- "Repeat the spanning tree root move ten times each way and give me the worst loss, not the average"
- "Stop after step 3 and move back from there, and time it"
- "Fail NX1 after the move, with the pings running, and show me how long each path is down"
- "Here are my real core configs. Build the same lab from them and run the same move"

## Related Resources

- Run it yourself: [catalyst-to-nexus-core-cutover](https://github.com/netpilot-labs/network-labs/tree/main/cisco/catalyst-to-nexus-core-cutover) in network-labs
- [Network migration lab](https://www.netpilot.io/network-migration-lab?utm_source=github&utm_medium=organic&utm_campaign=2027-01-cisco-core-replacement) · [Network cutover rehearsal](https://www.netpilot.io/blog/network-cutover-rehearsal?utm_source=github&utm_medium=organic&utm_campaign=2027-01-cisco-core-replacement)
- [Cisco to Arista migration](vendor-migration-cisco-to-arista.md) · [Any vendor swap, with a go or no-go](vendor-migration-rehearsal.md)
- [Firmware upgrade failover test](firmware-upgrade-failover.md)
- [RFC 2281: Cisco Hot Standby Router Protocol](https://www.rfc-editor.org/rfc/rfc2281)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=Next%20month%20we%20replace%20our%20two%20old%20Cisco%20Catalyst%20core%20switches%20with%20two%20Cisco%20Nexus%20switches.%20Today%20CORE1%20and%20CORE2%20run%20HSRP%20gateways%20for%20the%20users%20in%20VLAN%2010%20and%20the%20servers%20in%20VLAN%2020%2C%20two%20access%20switches%20each%20have%20a%20trunk%20to%20both%20cores%2C%20and%20OSPF%20runs%20up%20to%20a%20WAN%20router.%20Build%20this%20network%20with%20the%20new%20Nexus%20pair%2C%20NX1%20and%20NX2%2C%20already%20cabled%20in%20beside%20the%20old%20core.%20Put%20a%20host%20in%20each%20VLAN%20and%20one%20behind%20the%20WAN%20router.%0A%0ACheck%20that%20everything%20works%20on%20the%20old%20core%20first.%20Then%20move%20the%20live%20traffic%20over%20to%20the%20Nexus%20pair%20one%20step%20at%20a%20time%2C%20with%20pings%20running%20the%20whole%20time%20between%20the%20users%2C%20the%20servers%20and%20the%20WAN%20host.%20When%20everything%20runs%20on%20the%20Nexus%20pair%2C%20move%20it%20all%20back%20to%20the%20Catalyst%20pair%20with%20the%20pings%20still%20running.%0A%0ATime%20the%20move%20and%20the%20way%20back%2C%20and%20tell%20me%20how%20much%20traffic%20each%20step%20lost.%20Finish%20with%20the%20same%20checks%20before%20the%20move%2C%20after%20the%20move%20and%20after%20the%20way%20back%2C%20the%20order%20of%20steps%20to%20use%2C%20and%20whether%20we%20are%20ready%20for%20the%20change%20window%2E)
