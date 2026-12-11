# Juniper Provider Change Rehearsal: a Junos Edge and an Arista Fabric, Checked Before the Window

Describe your provider network and the change on Saturday's ticket in plain words, and NetPilot builds it on real Junos and Arista EOS, runs your checks, applies the change, runs the same checks again and tells you whether it is safe for the window.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=We%20are%20a%20hosting%20provider.%20Build%20a%20lab%20of%20our%20network%3A%20a%20Junos%20router%20as%20our%20edge%20%28AS%2065020%29%20with%20eBGP%20to%20our%20transit%20provider%20%28an%20Arista%20EOS%20router%2C%20AS%2064500%2C%20with%20an%20internet%20test%20server%20behind%20it%29%2C%20and%20a%20small%20data-center%20fabric%20behind%20the%20edge%3A%20one%20Junos%20switch%20as%20spine%2C%20one%20Arista%20EOS%20leaf%20and%20one%20Junos%20switch%20leaf%2C%20EVPN-VXLAN%2C%20with%20a%20tenant%20host%20on%20each%20leaf.%20Then%20validate%20change%20CHG-3107%20before%20Saturday%27s%20window%3A%20turn%20up%20customer%20ACME-HOSTING%20with%20a%20new%20tenant%20subnet%20stretched%20across%20both%20leaves%2C%20announce%20its%20public%20%2F24%20from%20our%20edge%20to%20the%20transit%2C%20and%20tighten%20the%20edge%27s%20export%20policy%20so%20only%20our%20aggregates%20and%20customer%20%2F24s%20go%20out.%20Run%20the%20pre-checks%20first%20%28the%20transit%20BGP%20session%2C%20the%20routes%20the%20transit%20receives%20from%20us%2C%20the%20fabric%27s%20EVPN%20sessions%2C%20the%20new%20customer%27s%20hosts%20on%20the%20Junos%20leaf%20and%20the%20Arista%20leaf%20pinging%20each%20other%2C%20each%20host%20reaching%20the%20internet%20test%20server%29%2C%20apply%20the%20change%2C%20run%20the%20same%20checks%20again%20and%20tell%20me%20if%20it%20is%20safe%20for%20the%20window.), or paste it:

> We are a hosting provider. Build a lab of our network: a Junos router as our edge (AS 65020) with eBGP to our transit provider (an Arista EOS router, AS 64500, with an internet test server behind it), and a small data-center fabric behind the edge: one Junos switch as spine, one Arista EOS leaf and one Junos switch leaf, EVPN-VXLAN, with a tenant host on each leaf. Then validate change CHG-3107 before Saturday's window: turn up customer ACME-HOSTING with a new tenant subnet stretched across both leaves, announce its public /24 from our edge to the transit, and tighten the edge's export policy so only our aggregates and customer /24s go out. Run the pre-checks first (the transit BGP session, the routes the transit receives from us, the fabric's EVPN sessions, the new customer's hosts on the Junos leaf and the Arista leaf pinging each other, each host reaching the internet test server), apply the change, run the same checks again and tell me if it is safe for the window.

Swap in your own change: the customer, the subnet, the policy and the checks are all plain words. The prompt gives no IP plan or interface names. The agent picks them and tells you what it chose.

## What You'll Build

![EDGE1 (Juniper vJunos-router, AS 65020) links to TRANSIT (Arista cEOS, AS 64500) over eBGP and to LEAF1-EOS (Arista cEOS border leaf) over eBGP in vrf PUBLIC. INET-SRV sits behind TRANSIT. SPINE1 (Juniper vJunos-switch, route reflector, AS 65100) links to LEAF1-EOS and LEAF2-JNPR (Juniper vJunos-switch) with OSPF and iBGP EVPN. TENANT-A1 and ACME1 sit on LEAF1-EOS, TENANT-A2 and ACME2 on LEAF2-JNPR](images/juniper-provider-change-rehearsal.png)

- 10 nodes: a Junos edge router, an Arista transit with an internet test server, a Junos spine, an Arista border leaf, a Junos leaf and five hosts
- eBGP from the edge to the transit and to the fabric's border leaf
- An EVPN-VXLAN fabric across Junos and Arista: OSPF underlay, iBGP EVPN with the spine as route reflector
- The change: a new customer VLAN and VNI on both leaves, its /24 announced to the transit, and a new export policy on the edge
- The same checks before and after: the transit session, the routes the transit receives, the EVPN sessions, the customer's hosts across both vendors and every host to the internet

## What Came Back

On our recorded run, 2026-12-10, one prompt and one turn:

- Before the first check, the agent caught a Junos and Arista EVPN mismatch on its own. The Arista leaf held the Junos leaf's EVPN routes as valid and active, yet built no tunnel, and a host on the Junos leaf could not reach its gateway. The Junos switch sends its EVPN routes with the VNI as the Ethernet tag, and the Arista leaf's per-VLAN instance expected tag 0. It moved the Arista leaf's VLAN into a VLAN-aware bundle, the host got 3 of 3, and it wrote the change's own Arista lines the same way.
- The pre-checks found that the transit received 5 prefixes from the edge, 4 of them leaks.
- The change ran in three steps: the Junos leaf, the Arista leaf, then the Junos edge's new export policy under `commit confirmed 10`. The existing tenant pinged the internet server 5 times a second the whole way: 0 of 1,217 lost, 0 BGP flaps.
- After the change, 5 of 5 checks passed and the transit received exactly 2 prefixes: the aggregate and the customer's /24 (5 to 2). The customer's hosts on the Arista leaf and the Junos leaf reached each other 5 of 5.
- The verdict: go for the window, with 2 conditions. The transit's prefix filter, IRR and ROA must cover the customer's /24, and the aggregate already went out with an AS_SET before the change. It gave the fix and the final config lines for the change ticket.

Every result is a show command you can run yourself on the device.

## Run It Yourself

The topology, the startup configs before and after the change, and the change in three steps are the [public lab](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/provider-edge-dc-fabric-junos-arista). Deploy it with containerlab on your own Linux host.

## Concepts Demonstrated

- Change validation: the same checks before and after a change, on each vendor's own CLI, with traffic running through it
- Junos and Arista EVPN-VXLAN interop, and the Ethernet tag detail that keeps routes valid but builds no tunnel
- A tighter BGP export policy at a provider edge, swapped under `commit confirmed` with a rollback ready
- A customer turn-up across a mixed-vendor fabric, from VLAN and VNI to the /24 at the transit

## Vendors Used

- Juniper vJunos-router 26.2R1.7 (edge), your own image, uploaded once to your lab VM
- Juniper vJunos-switch 26.2R1.7 (spine and leaf), your own image, uploaded once to your lab VM
- Arista cEOS 4.36.1F (transit and border leaf), your own image, uploaded once to your lab VM
- Linux hosts (network-multitool), a public image

## Difficulty

⭐⭐⭐ Advanced

## Variations to Try

- "Roll the edge policy back with `rollback 1` and show the transit's routes go back to 5"
- "Fix the AS_SET on the aggregate and show what the transit receives"
- "Fail the Arista leaf's uplink to the spine during the change and show what the customer loses"
- "Turn up a second customer on the Junos leaf only and run the same checks"

## Related Resources

- [Run it yourself: the provider edge and DC fabric lab on Junos and Arista](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/provider-edge-dc-fabric-junos-arista)
- [Network change and design validation with NetPilot](https://www.netpilot.io/network-change-validation)
- [Dual-ISP BGP Edge Failover Test: a Cisco and a Juniper Edge](dual-isp-bgp-edge-failover-test.md)
- [Juniper EVPN-VXLAN on vJunos](../data-center/juniper-evpn-vxlan-vjunos.md)
- [RFC 8365: EVPN as a network virtualization overlay](https://www.rfc-editor.org/rfc/rfc8365)
- [Junos `commit confirmed`](https://www.juniper.net/documentation/us/en/software/junos/cli/topics/topic-map/junos-configuration-commit.html)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=We%20are%20a%20hosting%20provider.%20Build%20a%20lab%20of%20our%20network%3A%20a%20Junos%20router%20as%20our%20edge%20%28AS%2065020%29%20with%20eBGP%20to%20our%20transit%20provider%20%28an%20Arista%20EOS%20router%2C%20AS%2064500%2C%20with%20an%20internet%20test%20server%20behind%20it%29%2C%20and%20a%20small%20data-center%20fabric%20behind%20the%20edge%3A%20one%20Junos%20switch%20as%20spine%2C%20one%20Arista%20EOS%20leaf%20and%20one%20Junos%20switch%20leaf%2C%20EVPN-VXLAN%2C%20with%20a%20tenant%20host%20on%20each%20leaf.%20Then%20validate%20change%20CHG-3107%20before%20Saturday%27s%20window%3A%20turn%20up%20customer%20ACME-HOSTING%20with%20a%20new%20tenant%20subnet%20stretched%20across%20both%20leaves%2C%20announce%20its%20public%20%2F24%20from%20our%20edge%20to%20the%20transit%2C%20and%20tighten%20the%20edge%27s%20export%20policy%20so%20only%20our%20aggregates%20and%20customer%20%2F24s%20go%20out.%20Run%20the%20pre-checks%20first%20%28the%20transit%20BGP%20session%2C%20the%20routes%20the%20transit%20receives%20from%20us%2C%20the%20fabric%27s%20EVPN%20sessions%2C%20the%20new%20customer%27s%20hosts%20on%20the%20Junos%20leaf%20and%20the%20Arista%20leaf%20pinging%20each%20other%2C%20each%20host%20reaching%20the%20internet%20test%20server%29%2C%20apply%20the%20change%2C%20run%20the%20same%20checks%20again%20and%20tell%20me%20if%20it%20is%20safe%20for%20the%20window.)
