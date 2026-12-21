# POC Lab for a Prospect's Cisco Network, With Your Arista Switch in It

Build the prospect's own Cisco design with the Arista switch you are selling placed inside it, and walk into the meeting with every check and a live failover already passed.

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=I%27m%20a%20pre-sales%20engineer%20with%20a%20POC%20on%20Thursday.%20Build%20a%20lab%20of%20my%20prospect%27s%20network%3A%20two%20Cisco%20IOS%20core%20routers%20%28CORE1%2C%20CORE2%29%20in%20OSPF%20area%200%2C%20a%20Cisco%20branch%20edge%20router%20%28EDGE%29%20connected%20to%20both%20cores%2C%20and%20the%20new%20distribution%20switch%20we%20are%20selling%2C%20an%20Arista%20EOS%20switch%20%28DIST1%29%2C%20dual-homed%20to%20CORE1%20and%20CORE2%2C%20with%20two%20store%20subnets%20behind%20it%20%28a%20Linux%20host%20on%20each%2C%20STORE-A%20and%20STORE-B%29%20and%20a%20Linux%20server%20behind%20EDGE%20%28HQ-SRV%29.%20Then%20run%20the%20checks%20the%20prospect%27s%20architect%20will%20ask%20for%3A%20every%20OSPF%20adjacency%20up%20across%20the%20Cisco%20and%20Arista%20devices%2C%20both%20store%20subnets%20in%20the%20routing%20table%20of%20every%20Cisco%20router%2C%20STORE-A%20and%20STORE-B%20pinging%20HQ-SRV%2C%20and%20a%20failover%3A%20shut%20the%20CORE1%20link%20on%20DIST1%2C%20show%20the%20stores%20still%20reach%20HQ-SRV%20through%20CORE2%20and%20how%20long%20the%20reroute%20took%2C%20then%20bring%20the%20link%20back.%20Give%20me%20a%20check%20table%20before%20and%20after%20the%20failover%2C%20and%20tell%20me%20if%20it%20is%20ready%20for%20the%20meeting%2E) · [Run it yourself: the lab files](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/poc-cisco-core-arista-distribution)

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=I%27m%20a%20pre-sales%20engineer%20with%20a%20POC%20on%20Thursday.%20Build%20a%20lab%20of%20my%20prospect%27s%20network%3A%20two%20Cisco%20IOS%20core%20routers%20%28CORE1%2C%20CORE2%29%20in%20OSPF%20area%200%2C%20a%20Cisco%20branch%20edge%20router%20%28EDGE%29%20connected%20to%20both%20cores%2C%20and%20the%20new%20distribution%20switch%20we%20are%20selling%2C%20an%20Arista%20EOS%20switch%20%28DIST1%29%2C%20dual-homed%20to%20CORE1%20and%20CORE2%2C%20with%20two%20store%20subnets%20behind%20it%20%28a%20Linux%20host%20on%20each%2C%20STORE-A%20and%20STORE-B%29%20and%20a%20Linux%20server%20behind%20EDGE%20%28HQ-SRV%29.%20Then%20run%20the%20checks%20the%20prospect%27s%20architect%20will%20ask%20for%3A%20every%20OSPF%20adjacency%20up%20across%20the%20Cisco%20and%20Arista%20devices%2C%20both%20store%20subnets%20in%20the%20routing%20table%20of%20every%20Cisco%20router%2C%20STORE-A%20and%20STORE-B%20pinging%20HQ-SRV%2C%20and%20a%20failover%3A%20shut%20the%20CORE1%20link%20on%20DIST1%2C%20show%20the%20stores%20still%20reach%20HQ-SRV%20through%20CORE2%20and%20how%20long%20the%20reroute%20took%2C%20then%20bring%20the%20link%20back.%20Give%20me%20a%20check%20table%20before%20and%20after%20the%20failover%2C%20and%20tell%20me%20if%20it%20is%20ready%20for%20the%20meeting%2E), or paste it:

> I'm a pre-sales engineer with a POC on Thursday. Build a lab of my prospect's network: two Cisco IOS core routers (CORE1, CORE2) in OSPF area 0, a Cisco branch edge router (EDGE) connected to both cores, and the new distribution switch we are selling, an Arista EOS switch (DIST1), dual-homed to CORE1 and CORE2, with two store subnets behind it (a Linux host on each, STORE-A and STORE-B) and a Linux server behind EDGE (HQ-SRV). Then run the checks the prospect's architect will ask for: every OSPF adjacency up across the Cisco and Arista devices, both store subnets in the routing table of every Cisco router, STORE-A and STORE-B pinging HQ-SRV, and a failover: shut the CORE1 link on DIST1, show the stores still reach HQ-SRV through CORE2 and how long the reroute took, then bring the link back. Give me a check table before and after the failover, and tell me if it is ready for the meeting.

## What You'll Build

![HQ-SRV (Linux) behind EDGE (Cisco IOL). EDGE links to CORE1 and CORE2 (Cisco IOL), which link to each other, all in OSPF area 0. DIST1 (Arista cEOS) is dual-homed to CORE1 and CORE2, with STORE-A and STORE-B (Linux) behind it on their own subnets](images/poc-prospect-cisco-network-arista.png)

- Seven devices: three Cisco IOL routers, one Arista cEOS switch and three Linux hosts
- OSPF area 0 across both vendors, the Arista switch dual-homed to the two Cisco cores
- The checks an architect asks for: OSPF neighbors, the store routes on every Cisco router, store to headquarters pings
- One uplink shut and restored with pings running, and a check table for before, during and after

## Concepts Demonstrated

- A POC on the prospect's design instead of a generic demo topology
- Interop shown on both CLIs: the Cisco side and the Arista side each list the other as a full OSPF neighbor
- A failover with a number, ready to repeat live in the meeting
- The dead timer question: why one core router keeps a neighbor after the far port is shut, and what BFD changes

## What the Recorded Run Showed

The prompt ran as written on 2026-12-21, in one turn.

- 5 of 5 checks passed before the failover, 5 of 5 during it and 5 of 5 after it
- 0 of 660 pings from the two stores were lost while the uplink to CORE1 was shut, and the longest gap between replies was 0.22 s
- CORE1 kept DIST1 as a neighbor for 38.8 s, until its OSPF dead timer ran out. The agent flagged it as a question the architect may ask, and offered BFD as the next step

## Vendors Used

- Cisco IOL 17.12.1
- Arista cEOS 4.36.1F
- Linux hosts (network-multitool)

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Add BFD between the cores and DIST1 and run the failover again"
- "Replace the Cisco core with Juniper and run the same checks"
- "Add a second Arista distribution switch and fail the whole of DIST1"
- "Write the final configs and the check table as one page I can hand to the prospect"

## Related Resources

- [NetPilot: Network POC Lab](https://www.netpilot.io/poc-network-lab)
- [Watch the run](https://www.youtube.com/watch?v=P2mKHyXzn6I)
- [Related: Customer-Matched POC Demo Lab](../poc/customer-matched-demo-lab.md), a BGP edge matched to a customer
- [Related: Cisco to Arista Migration](../change-validation/vendor-migration-cisco-to-arista.md), the next step when the prospect says yes
- [Arista EOS: OSPFv2](https://www.arista.com/en/um-eos/eos-open-shortest-path-first-version-2)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=I%27m%20a%20pre-sales%20engineer%20with%20a%20POC%20on%20Thursday.%20Build%20a%20lab%20of%20my%20prospect%27s%20network%3A%20two%20Cisco%20IOS%20core%20routers%20%28CORE1%2C%20CORE2%29%20in%20OSPF%20area%200%2C%20a%20Cisco%20branch%20edge%20router%20%28EDGE%29%20connected%20to%20both%20cores%2C%20and%20the%20new%20distribution%20switch%20we%20are%20selling%2C%20an%20Arista%20EOS%20switch%20%28DIST1%29%2C%20dual-homed%20to%20CORE1%20and%20CORE2%2C%20with%20two%20store%20subnets%20behind%20it%20%28a%20Linux%20host%20on%20each%2C%20STORE-A%20and%20STORE-B%29%20and%20a%20Linux%20server%20behind%20EDGE%20%28HQ-SRV%29.%20Then%20run%20the%20checks%20the%20prospect%27s%20architect%20will%20ask%20for%3A%20every%20OSPF%20adjacency%20up%20across%20the%20Cisco%20and%20Arista%20devices%2C%20both%20store%20subnets%20in%20the%20routing%20table%20of%20every%20Cisco%20router%2C%20STORE-A%20and%20STORE-B%20pinging%20HQ-SRV%2C%20and%20a%20failover%3A%20shut%20the%20CORE1%20link%20on%20DIST1%2C%20show%20the%20stores%20still%20reach%20HQ-SRV%20through%20CORE2%20and%20how%20long%20the%20reroute%20took%2C%20then%20bring%20the%20link%20back.%20Give%20me%20a%20check%20table%20before%20and%20after%20the%20failover%2C%20and%20tell%20me%20if%20it%20is%20ready%20for%20the%20meeting%2E)
