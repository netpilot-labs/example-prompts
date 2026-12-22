# GPU Cloud Site Network on Arista and SONiC: Test the Design Before You Cable It

Describe the network of a new GPU site while the switches are still on order, and NetPilot builds it on real Arista EOS and SONiC, checks that your customers are kept apart, hangs a spine on purpose and tells you what each customer lost.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=We%27re%20building%20a%20new%20GPU%20cloud%20site%20and%20the%20switches%20arrive%20in%20six%20weeks.%20Build%20its%20network%20as%20a%20lab%20now%2C%20so%20we%20can%20test%20the%20design%20before%20we%20cable%20it.%20Two%20SONiC%20spines%20%28SPINE1%2C%20SPINE2%29%20and%20four%20leaf%20switches%2C%20one%20per%20rack%3A%20LEAF1%20and%20LEAF2%20run%20Arista%20EOS%2C%20LEAF3%20and%20LEAF4%20run%20SONiC.%20eBGP%20between%20the%20leaves%20and%20the%20spines%2C%20EVPN-VXLAN%20on%20top%2C%20and%20a%20separate%20VRF%20for%20each%20customer.%20Customer%20A%20has%20a%20GPU%20server%20in%20racks%201%20and%203%2C%20customer%20B%20has%20one%20in%20racks%202%20and%204%20%28Linux%20hosts%29%2C%20each%20server%20in%20its%20own%20subnet.%0A%0AThen%20run%20our%20sign-off%20checks%3A%20every%20BGP%20and%20EVPN%20session%20up%2C%20each%20customer%27s%20servers%20reaching%20each%20other%20between%20the%20Arista%20racks%20and%20the%20SONiC%20racks%2C%20and%20nothing%20passing%20between%20customer%20A%20and%20customer%20B.%0A%0AThen%20test%20the%20failure%20we%20worry%20about%20most%3A%20a%20spine%20hangs.%20Its%20ports%20stay%20lit%20but%20it%20stops%20forwarding%2C%20while%20both%20customers%27%20traffic%20is%20crossing%20it.%20Time%20how%20long%20each%20customer%20loses%20traffic%2C%20then%20bring%20the%20spine%20back.%0A%0AGive%20me%20a%20table%20of%20every%20check%20with%20pass%20or%20fail%2C%20and%20tell%20me%20if%20this%20design%20is%20safe%20to%20cable%2E), or paste it:

> We're building a new GPU cloud site and the switches arrive in six weeks. Build its network as a lab now, so we can test the design before we cable it. Two SONiC spines (SPINE1, SPINE2) and four leaf switches, one per rack: LEAF1 and LEAF2 run Arista EOS, LEAF3 and LEAF4 run SONiC. eBGP between the leaves and the spines, EVPN-VXLAN on top, and a separate VRF for each customer. Customer A has a GPU server in racks 1 and 3, customer B has one in racks 2 and 4 (Linux hosts), each server in its own subnet.
>
> Then run our sign-off checks: every BGP and EVPN session up, each customer's servers reaching each other between the Arista racks and the SONiC racks, and nothing passing between customer A and customer B.
>
> Then test the failure we worry about most: a spine hangs. Its ports stay lit but it stops forwarding, while both customers' traffic is crossing it. Time how long each customer loses traffic, then bring the spine back.
>
> Give me a table of every check with pass or fail, and tell me if this design is safe to cable.

Then ask what the failure detection is worth, in the same chat:

> Now show my team what that fast failure detection is worth. Take BFD off every fabric session, hang the same spine the same way and time each customer again. Then put BFD back and run every check once more. Show both hangs side by side in one table, and give me the final configs.

Swap in your own site: the racks, the switch software, the customers and the failure are all plain words. The prompt gives no IP plan. The agent picks one and tells you what it chose.

## What You'll Build

![SPINE1 and SPINE2 (SONiC, AS 65000) each link to LEAF1 and LEAF2 (Arista cEOS, AS 65001 and 65002) and LEAF3 and LEAF4 (SONiC, AS 65003 and 65004). GPU-A1 (customer A) sits on LEAF1, GPU-B2 (customer B) on LEAF2, GPU-A3 (customer A) on LEAF3, GPU-B4 (customer B) on LEAF4](images/ai-cloud-site-arista-sonic.png)

- 10 nodes: two SONiC spines, two Arista EOS leaves, two SONiC leaves and four Linux hosts standing in for GPU servers
- eBGP between every leaf and both spines, with BFD on every session
- EVPN-VXLAN on top, one VRF per customer carried as type 5 routes
- Customer A in racks 1 and 3, customer B in racks 2 and 4, each server in its own subnet
- A hung spine: it stops forwarding, its ports stay up

## What Came Back

On our recorded run, 2026-12-22, two prompts in one chat:

- 16 of 16 sign-off checks passed: 8 of 8 BGP, EVPN and BFD sessions, each customer's servers reaching each other from an Arista rack to a SONiC rack, and 0 of 5 pings between the customers in all 8 directions.
- With SPINE2 hung and both customers on it, each customer lost 2.08 seconds. The agent had put BFD in its first design.
- With BFD taken off, the same hang took customer B offline for 173.06 seconds and customer A for 10.40. The leaves dropped the hung spine only when the 180 second BGP hold timer ran out.
- With BFD back, on the same paths: 0.82 seconds for customer B and 2.07 for customer A. Every check passed again.

Every result is a show command you can run yourself on the device.

## Run It Yourself

The topology and every device config are the [public lab](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/ai-cloud-site-arista-sonic). Deploy it with containerlab on your own Linux host.

## Concepts Demonstrated

- Design validation before the hardware arrives, on the switch software you ordered
- Arista EOS and SONiC in one EVPN-VXLAN fabric, with explicit route targets on both
- Tenant separation proven twice: with pings and in each VRF's routing table
- Why a hung switch is worse than a dead link, and what BFD changes

## Vendors Used

- SONiC (`docker-sonic-vs`, 202511 branch, FRR 10.4.1), preloaded on every lab VM
- Arista cEOS 4.36.1F, your own image, uploaded once to your lab VM
- Linux hosts (network-multitool), a public image

## Difficulty

⭐⭐⭐ Advanced

## Variations to Try

- "Shut one uplink on LEAF3 and time what customer A loses"
- "Add customer C in racks 1 and 4 while A and B keep pinging, and show me they lose nothing"
- "Add racks 5 and 6 on Arista and run every check again"
- "Hang SPINE1 instead and show me the same table"

## Related Resources

- [We tested a GPU site's network before the switches arrived](https://www.netpilot.io/blog/ai-data-center-network-design-test), the full run · [watch it](https://www.youtube.com/watch?v=Wr0Y3nEdoGE)
- [Run it yourself: the Arista and SONiC site lab](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/ai-cloud-site-arista-sonic)
- [Multi-Tenant VRFs with EVPN](multi-tenant-vrfs-evpn.md)
- [SONiC Leaf-Spine with eBGP and ECMP](sonic-bgp-leaf-spine-ecmp.md)
- [RFC 5880: Bidirectional Forwarding Detection](https://www.rfc-editor.org/rfc/rfc5880)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=We%27re%20building%20a%20new%20GPU%20cloud%20site%20and%20the%20switches%20arrive%20in%20six%20weeks.%20Build%20its%20network%20as%20a%20lab%20now%2C%20so%20we%20can%20test%20the%20design%20before%20we%20cable%20it.%20Two%20SONiC%20spines%20%28SPINE1%2C%20SPINE2%29%20and%20four%20leaf%20switches%2C%20one%20per%20rack%3A%20LEAF1%20and%20LEAF2%20run%20Arista%20EOS%2C%20LEAF3%20and%20LEAF4%20run%20SONiC.%20eBGP%20between%20the%20leaves%20and%20the%20spines%2C%20EVPN-VXLAN%20on%20top%2C%20and%20a%20separate%20VRF%20for%20each%20customer.%20Customer%20A%20has%20a%20GPU%20server%20in%20racks%201%20and%203%2C%20customer%20B%20has%20one%20in%20racks%202%20and%204%20%28Linux%20hosts%29%2C%20each%20server%20in%20its%20own%20subnet.%0A%0AThen%20run%20our%20sign-off%20checks%3A%20every%20BGP%20and%20EVPN%20session%20up%2C%20each%20customer%27s%20servers%20reaching%20each%20other%20between%20the%20Arista%20racks%20and%20the%20SONiC%20racks%2C%20and%20nothing%20passing%20between%20customer%20A%20and%20customer%20B.%0A%0AThen%20test%20the%20failure%20we%20worry%20about%20most%3A%20a%20spine%20hangs.%20Its%20ports%20stay%20lit%20but%20it%20stops%20forwarding%2C%20while%20both%20customers%27%20traffic%20is%20crossing%20it.%20Time%20how%20long%20each%20customer%20loses%20traffic%2C%20then%20bring%20the%20spine%20back.%0A%0AGive%20me%20a%20table%20of%20every%20check%20with%20pass%20or%20fail%2C%20and%20tell%20me%20if%20this%20design%20is%20safe%20to%20cable%2E)
