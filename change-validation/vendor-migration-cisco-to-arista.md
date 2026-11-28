# Cisco to Arista Migration: Prove the Swap Before the Purchase Order

Build the network you run today on real Cisco, swap the distribution switches for Arista with the configs translated, and run the same checks on both before anyone signs the order.

## The Prompts

Open the first one [prefilled in NetPilot](https://app.netpilot.io/?prompt=This%20is%20the%20network%20we%20run%20today%2C%20all%20Cisco%3A%20a%20core%20router%2C%20two%20distribution%20switches%20running%20HSRP%20for%20a%20users%20VLAN%20and%20a%20servers%20VLAN%20with%20OSPF%20up%20to%20the%20core%2C%20an%20ACL%20that%20stops%20users%20from%20reaching%20the%20servers%20on%20the%20web%20port%2C%20and%20an%20access%20switch%20with%20one%20user%20and%20one%20server%20on%20it.%20Build%20it%20and%20run%20the%20checks%20we%20would%20sign%20off%20a%20change%20with%3A%20OSPF%20neighbors%2C%20routes%2C%20the%20user%20reaching%20the%20server%20and%20the%20core%2C%20the%20ACL%2C%20and%20a%20timed%20failure%20of%20the%20active%20distribution%20switch.%20Keep%20the%20results%20as%20the%20baseline.), or paste it:

> This is the network we run today, all Cisco: a core router, two distribution switches running HSRP for a users VLAN and a servers VLAN with OSPF up to the core, an ACL that stops users from reaching the servers on the web port, and an access switch with one user and one server on it. Build it and run the checks we would sign off a change with: OSPF neighbors, routes, the user reaching the server and the core, the ACL, and a timed failure of the active distribution switch. Keep the results as the baseline.

When it reports the baseline, send the second one in the same chat:

> We're replacing the two distribution switches with Arista. Translate their Cisco configs to Arista, swap them in with the core and the access switch unchanged, and run exactly the same checks. Give me a before and after table. Is it safe to place the order?

## What You'll Build

![CORE (Cisco IOL) links to DIST1 and DIST2 over OSPF. DIST1 (active) and DIST2 (standby) are Cisco in the baseline and Arista cEOS after the swap, trunked to each other and to ACC1 (Cisco IOL-L2). USER1 on the users VLAN and SRV1 on the servers VLAN hang off ACC1](images/vendor-migration-cisco-to-arista.png)

- The baseline, all Cisco: a core router, two distribution switches with HSRP for a users VLAN and a servers VLAN, OSPF to the core, a web-blocking access list on the users VLAN, an access switch, a user and a server
- The same checks the agent names and runs: OSPF neighbors, routes, user to server and core, the access list, and a timed failure of the active distribution switch
- The swap: the two distribution switches on Arista cEOS with HSRP translated to VRRP and the access list and OSPF rewritten, the core and access switch untouched, both labs side by side
- A before and after table and a verdict: is it safe to place the order

## Concepts Demonstrated

- Behavioral equivalence: the same checks on both sides, read on each vendor's own CLI, not a config that merely loads
- HSRP to VRRP: the gateway MAC changes at cutover, so hosts re-learn it
- A timed failover on both vendors, so the order comes with a number
- What a translated config hides: a line accepted at boot can still do nothing, and only traffic shows it

## What the Recorded Run Showed

Both prompts ran as written on 2026-11-28, about 34 minutes in one chat.

- The Cisco baseline passed 6 of 6 after the agent caught a Cisco catch: the IOL-L2 image dropped `spanning-tree portfast edge` without a word, which turned a 10 second failover into 36. Fixed, the failover took 10.81 s
- After the swap, Arista passed 5 of 6. Failover got faster, 4.56 s, with VRRP taking over in about 2 s
- The web block did not filter in the lab: the user's web request got HTTP 200 on Arista while the access list read active. The verdict: do not place the order until the exact model and EOS release are confirmed to enforce an inbound access list on a VLAN interface
- It also flagged the gateway MAC change and a spanning-tree block that moved to DIST2

## Vendors Used

- Cisco IOL 17.12.1 (L3 and L2)
- Arista cEOS 4.36.1F
- Linux hosts (network-multitool)

## Difficulty

⭐⭐⭐ Advanced

## Variations to Try

- "Translate our Cisco core router to Arista too, and run the same checks"
- "Align the spanning-tree costs on the Arista side so the blocked port sits where it did on Cisco"
- "Add BFD on the core links and rerun the failover test on both labs"
- "Swap the distribution pair for Aruba AOS-CX instead and compare the two verdicts"

## Related Resources

- [Run it yourself: the lab files](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/cisco-to-arista-distribution-swap), both labs with the configs from this run
- [NetPilot blog: Cisco to Arista migration, proved in a lab](https://www.netpilot.io/blog/cisco-to-arista-migration-lab)
- [Watch the run](https://www.youtube.com/watch?v=0S3L_3ZcMG8)
- [NetPilot: Network migration lab](https://www.netpilot.io/network-migration-lab)
- [Related: Vendor Migration Rehearsal](vendor-migration-rehearsal.md), the full translate, diff, failover and go or no-go workflow
- [Related: Cisco to Aruba AOS-CX Migration](cisco-to-aruba-aos-cx-migration.md), the campus core variant
- [Arista EOS: VRRP](https://www.arista.com/en/um-eos/eos-virtual-router-redundancy-protocol-vrrp)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=This%20is%20the%20network%20we%20run%20today%2C%20all%20Cisco%3A%20a%20core%20router%2C%20two%20distribution%20switches%20running%20HSRP%20for%20a%20users%20VLAN%20and%20a%20servers%20VLAN%20with%20OSPF%20up%20to%20the%20core%2C%20an%20ACL%20that%20stops%20users%20from%20reaching%20the%20servers%20on%20the%20web%20port%2C%20and%20an%20access%20switch%20with%20one%20user%20and%20one%20server%20on%20it.%20Build%20it%20and%20run%20the%20checks%20we%20would%20sign%20off%20a%20change%20with%3A%20OSPF%20neighbors%2C%20routes%2C%20the%20user%20reaching%20the%20server%20and%20the%20core%2C%20the%20ACL%2C%20and%20a%20timed%20failure%20of%20the%20active%20distribution%20switch.%20Keep%20the%20results%20as%20the%20baseline.)
