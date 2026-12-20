# IPv4 Works, IPv6 Does Not: a Dual-Stack Filter Fault on Nokia SR Linux and FRR

Build a dual-stack network on free images where both OSPF neighbors are Full and IPv4 pings end to end, and watch IPv6 fail for a reason the routing table does not show.

## The Prompt
Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20dual-stack%20lab%20named%20ipv6-dual-stack-filter%20on%20free%20images%3A%20R1%20is%20Nokia%20SR%20Linux%2C%20R2%20is%20FRR%2C%20and%20a%20Linux%20host%20behind%20each%20router%20%28HOST-A%20behind%20R1%2C%20HOST-B%20behind%20R2%29.%20Addressing%3A%20HOST-A%20LAN%2010.1.1.0%2F24%20and%202001%3Adb8%3A1%3A%3A%2F64%2C%20the%20R1%20to%20R2%20link%2010.0.12.0%2F30%20and%202001%3Adb8%3A12%3A%3A%2F64%20%28R1%20is%20.1%20and%20%3A%3A1%2C%20R2%20is%20.2%20and%20%3A%3A2%29%2C%20HOST-B%20LAN%2010.2.2.0%2F24%20and%202001%3Adb8%3A2%3A%3A%2F64.%20Routers%20use%20.1%20and%20%3A%3A1%20on%20each%20LAN%2C%20hosts%20use%20.10%20and%20%3A%3A10%20with%20their%20router%20as%20the%20default%20gateway%20for%20both%20IPv4%20and%20IPv6.%20Loopbacks%3A%20R1%2010.255.0.1%2F32%20and%202001%3Adb8%3Aff%3A%3A1%2F128%2C%20R2%2010.255.0.2%2F32%20and%202001%3Adb8%3Aff%3A%3A2%2F128.%20Run%20OSPFv2%20for%20IPv4%20and%20OSPFv3%20for%20IPv6%20in%20area%200%20on%20the%20link%20and%20loopbacks%2C%20the%20link%20as%20point-to-point%20in%20both%2C%20the%20LANs%20advertised%20as%20passive.%20On%20R1%2C%20protect%20the%20link%20to%20R2%20with%20an%20inbound%20IPv4%20filter%20that%20accepts%20ICMP%2C%20OSPF%2C%20SSH%20and%20BGP%20and%20drops%20everything%20else%2C%20and%20an%20inbound%20IPv6%20filter%20written%20the%20same%20way%3A%20accept%20ICMPv6%20echo%20request%20and%20echo%20reply%20only%2C%20OSPF%2C%20SSH%20and%20BGP%2C%20and%20drop%20everything%20else.%20Deploy%20it%2C%20then%20show%20me%20ping%20from%20HOST-A%20to%20HOST-B%20over%20IPv4%20and%20over%20IPv6%2C%20the%20OSPF%20and%20OSPFv3%20neighbors%2C%20the%20IPv6%20route%20to%202001%3Adb8%3A2%3A%3A%2F64%20on%20R1%2C%20and%20R1%27s%20IPv6%20neighbor%20table.%20Do%20not%20fix%20anything.), or paste it:

> Build a dual-stack lab named ipv6-dual-stack-filter on free images: R1 is Nokia SR Linux, R2 is FRR, and a Linux host behind each router (HOST-A behind R1, HOST-B behind R2). Addressing: HOST-A LAN 10.1.1.0/24 and 2001:db8:1::/64, the R1 to R2 link 10.0.12.0/30 and 2001:db8:12::/64 (R1 is .1 and ::1, R2 is .2 and ::2), HOST-B LAN 10.2.2.0/24 and 2001:db8:2::/64. Routers use .1 and ::1 on each LAN, hosts use .10 and ::10 with their router as the default gateway for both IPv4 and IPv6. Loopbacks: R1 10.255.0.1/32 and 2001:db8:ff::1/128, R2 10.255.0.2/32 and 2001:db8:ff::2/128. Run OSPFv2 for IPv4 and OSPFv3 for IPv6 in area 0 on the link and loopbacks, the link as point-to-point in both, the LANs advertised as passive. On R1, protect the link to R2 with an inbound IPv4 filter that accepts ICMP, OSPF, SSH and BGP and drops everything else, and an inbound IPv6 filter written the same way: accept ICMPv6 echo request and echo reply only, OSPF, SSH and BGP, and drop everything else. Deploy it, then show me ping from HOST-A to HOST-B over IPv4 and over IPv6, the OSPF and OSPFv3 neighbors, the IPv6 route to 2001:db8:2::/64 on R1, and R1's IPv6 neighbor table. Do not fix anything.

The prompt stops at the symptom, so the diagnosis is yours. The lab's answer key has the cause and the fix.

## What You'll Build
![HOST-A (Linux host) on R1 e1-2, R1 (Nokia SR Linux) e1-1 to R2 (FRR) eth1 on 10.0.12.0/30 and 2001:db8:12::/64, R2 eth2 to HOST-B (Linux host). R1 has inbound filters R2-IN-V4 and R2-IN-V6 on e1-1. OSPFv2 and OSPFv3 in area 0](images/ipv6-fails-ipv4-works-acl-neighbor-discovery.png)

- One Nokia SR Linux router (R1), one FRR router (R2) and two Linux hosts, all on free images
- IPv4 and IPv6 on every link and loopback, OSPFv2 and OSPFv3 in area 0
- An inbound IPv4 filter and an inbound IPv6 filter on R1's link to R2, the IPv6 one written like its IPv4 twin
- The symptom: IPv4 from HOST-A to HOST-B works, IPv6 does not

## What Came Back

On a recorded run the prompt built and deployed the lab and showed the symptom without changing anything. HOST-A reached HOST-B 3 of 3 over IPv4 and 0 of 3 over IPv6. OSPFv2 and OSPFv3 were both Full, and R1 held 2001:db8:2::/64 from OSPFv3 via R2's link-local address. R1's ARP table had 10.0.12.2, while its IPv6 neighbor table on ethernet-1/1 had 0 entries, and `ping6 2001:db8:12::2` from R1 answered `Address unreachable`.

The cause: the IPv6 filter accepts ICMPv6 echo only, so it drops neighbor solicitations and advertisements (ICMPv6 types 135 and 136). IPv4 never meets that problem because ARP is not IP. On R1's CLI, accepting 135, 136 and packet-too-big brought IPv6 ping back, and accepting destination-unreachable, time-exceeded and parameter-problem brought back traceroute: 2001:db8:1::1, 2001:db8:12::2, 2001:db8:2::10.

## Concepts Demonstrated

- IPv6 neighbor discovery is ICMPv6, so an IPv6 filter copied from an IPv4 one breaks forwarding while ARP keeps IPv4 working
- OSPFv3 can be Full and the route installed while the next hop is unreachable: the routing table is not the forwarding path
- Reading the ARP and IPv6 neighbor tables side by side, and an ACL entry counter, to find a silent drop
- The ICMPv6 types a filter must accept (RFC 4890): 1, 2, 3 and 4 in transit, and 133 to 136 on the link

## Vendors Used

- Nokia SR Linux 25.10.1 (free, public)
- FRR 10.7.1 (free, public)
- Linux hosts

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Write the same IPv4 and IPv6 filters on R2 in FRR's Linux firewall and find what breaks"
- "Replace OSPFv3 with eBGP over IPv6 between R1 and R2 and check the session with the broken filter in place"
- "Turn on SLAAC on HOST-A and show which ICMPv6 types R1 must accept on that LAN"

## Related Resources

- [Run it yourself: the lab files, the fix and the answer key](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/ipv6-dual-stack-filter-srl-frr)
- [Reproduce a BGP Fault From Your Configs on Cisco IOS and Arista EOS, Then Prove the Fix](reproduce-fault-from-configs.md)
- [Troubleshooting Course Lab on Cisco and Arista: 3 Planted Faults, Each Proved](course-lab-planted-faults-cisco-arista.md)
- [RFC 4890, recommendations for filtering ICMPv6 messages in firewalls](https://www.rfc-editor.org/rfc/rfc4890)
- [RFC 4861, neighbor discovery for IPv6](https://www.rfc-editor.org/rfc/rfc4861)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=Build%20a%20dual-stack%20lab%20named%20ipv6-dual-stack-filter%20on%20free%20images%3A%20R1%20is%20Nokia%20SR%20Linux%2C%20R2%20is%20FRR%2C%20and%20a%20Linux%20host%20behind%20each%20router%20%28HOST-A%20behind%20R1%2C%20HOST-B%20behind%20R2%29.%20Addressing%3A%20HOST-A%20LAN%2010.1.1.0%2F24%20and%202001%3Adb8%3A1%3A%3A%2F64%2C%20the%20R1%20to%20R2%20link%2010.0.12.0%2F30%20and%202001%3Adb8%3A12%3A%3A%2F64%20%28R1%20is%20.1%20and%20%3A%3A1%2C%20R2%20is%20.2%20and%20%3A%3A2%29%2C%20HOST-B%20LAN%2010.2.2.0%2F24%20and%202001%3Adb8%3A2%3A%3A%2F64.%20Routers%20use%20.1%20and%20%3A%3A1%20on%20each%20LAN%2C%20hosts%20use%20.10%20and%20%3A%3A10%20with%20their%20router%20as%20the%20default%20gateway%20for%20both%20IPv4%20and%20IPv6.%20Loopbacks%3A%20R1%2010.255.0.1%2F32%20and%202001%3Adb8%3Aff%3A%3A1%2F128%2C%20R2%2010.255.0.2%2F32%20and%202001%3Adb8%3Aff%3A%3A2%2F128.%20Run%20OSPFv2%20for%20IPv4%20and%20OSPFv3%20for%20IPv6%20in%20area%200%20on%20the%20link%20and%20loopbacks%2C%20the%20link%20as%20point-to-point%20in%20both%2C%20the%20LANs%20advertised%20as%20passive.%20On%20R1%2C%20protect%20the%20link%20to%20R2%20with%20an%20inbound%20IPv4%20filter%20that%20accepts%20ICMP%2C%20OSPF%2C%20SSH%20and%20BGP%20and%20drops%20everything%20else%2C%20and%20an%20inbound%20IPv6%20filter%20written%20the%20same%20way%3A%20accept%20ICMPv6%20echo%20request%20and%20echo%20reply%20only%2C%20OSPF%2C%20SSH%20and%20BGP%2C%20and%20drop%20everything%20else.%20Deploy%20it%2C%20then%20show%20me%20ping%20from%20HOST-A%20to%20HOST-B%20over%20IPv4%20and%20over%20IPv6%2C%20the%20OSPF%20and%20OSPFv3%20neighbors%2C%20the%20IPv6%20route%20to%202001%3Adb8%3A2%3A%3A%2F64%20on%20R1%2C%20and%20R1%27s%20IPv6%20neighbor%20table.%20Do%20not%20fix%20anything.)
