# Dual-ISP BGP Edge Failover Test: a Cisco and a Juniper Edge, Timed Before the Build

State your internet edge design in plain words, and NetPilot builds it on real Cisco, Juniper and Arista CLIs with FRR as the two ISPs, checks both ISP sessions on each router, then fails the primary ISP the way circuits usually fail and times how long your users lose the internet.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=Here%27s%20our%20internet%20edge%20design.%20Two%20ISPs%20on%20FRR%2C%20with%20a%20test%20server%20on%20the%20internet%20behind%20both.%20A%20Cisco%20edge%20router%20peers%20eBGP%20with%20ISP%20A%2C%20a%20Juniper%20edge%20router%20peers%20eBGP%20with%20ISP%20B%2C%20iBGP%20between%20the%20two%20edges%2C%20and%20an%20Arista%20core%20switch%20behind%20them%20with%20a%20Linux%20host%20for%20our%20users.%20ISP%20A%20is%20the%20primary%20path%20both%20ways%2C%20ISP%20B%20is%20the%20backup.%20Build%20it%2C%20show%20me%20on%20each%20device%27s%20CLI%20that%20both%20ISP%20sessions%20are%20up%20and%20that%20traffic%20takes%20ISP%20A.%20Then%20fail%20ISP%20A%20the%20way%20circuits%20usually%20fail%2C%20the%20link%20stays%20up%20but%20nothing%20gets%20through%2C%20and%20time%20how%20long%20the%20host%20loses%20the%20server.), or paste it:

> Here's our internet edge design. Two ISPs on FRR, with a test server on the internet behind both. A Cisco edge router peers eBGP with ISP A, a Juniper edge router peers eBGP with ISP B, iBGP between the two edges, and an Arista core switch behind them with a Linux host for our users. ISP A is the primary path both ways, ISP B is the backup. Build it, show me on each device's CLI that both ISP sessions are up and that traffic takes ISP A. Then fail ISP A the way circuits usually fail, the link stays up but nothing gets through, and time how long the host loses the server.

Then, in the same chat ([prefilled](https://app.netpilot.io/?prompt=Add%20BFD%20to%20both%20ISP%20sessions%20and%20run%20the%20same%20failure%20again.%20How%20long%20is%20the%20outage%20now%3F) once the first prompt has built the lab):

> Add BFD to both ISP sessions and run the same failure again. How long is the outage now?

The prompt gives no IP plan, AS numbers or routing policy. The agent picks them and tells you what it chose.

## What You'll Build

![PC1 links to CORE (Arista cEOS, AS 65010). CORE links to EDGE-CSCO (Cisco IOL) and EDGE-JNPR (Juniper vJunos), which run iBGP to each other. EDGE-CSCO links to ISPA (FRR, AS 64500), EDGE-JNPR to ISPB (FRR, AS 64510). Both ISPs link to INET (FRR, AS 64999) with SRV behind it](images/dual-isp-bgp-edge-failover-test.png)

- A Cisco IOL edge router in eBGP with ISP A and a Juniper vJunos edge router in eBGP with ISP B
- iBGP between the two edges and an Arista cEOS core switch, with a Linux host for the users
- Two ISPs and the internet on FRR, with a test server behind them
- ISP A primary in both directions, ISP B the backup
- A silent ISP A failure (the link stays up, nothing passes) timed with a 5-per-second ping, then the same test with BFD

## What Came Back

On our run, recorded on 2026-11-28:

- The agent chose the plan itself: the enterprise in AS 65010, ISP A in AS 64500, ISP B in AS 64510, the internet in AS 64999, local preference 200 on routes from ISP A, our prefix prepended three times toward ISP B, OSPF inside and an iBGP mesh between the core and both edges.
- It picked vJunos for the Juniper edge on its own, because cRPD cannot run BGP without a licence.
- Both ISP sessions and the iBGP sessions were Established, and the host's traceroute to the server left through ISP A.
- With ISP A failed silently, the host lost the server for 174.08 s (836 of 989 probes). Both routers kept the session up until the 180 s BGP hold timer expired, then traffic moved to ISP B both ways. Failback lost 0 of 141 probes.

The follow-up:

- The agent added BFD at 300 ms × 3 on both ISP sessions, both ends, without resetting a BGP session.
- It caught one interop detail on the way: Cisco IOL's BFD echo mode is on by default and slowed the packets the FRR peer relies on, so ISP A would have taken 3 s to notice the failure instead of 0.9 s. It set `no bfd echo` on that port.
- The same failure took 1.24 s (5 of 695 probes): ISP A dropped the session 0.78 s after the cut, the Cisco edge 0.91 s after, and the first reply over ISP B came 0.5 s later. Failback lost 0 of 177.

The design, both tests and the fix took under an hour, and every result is a show command you can run yourself on the device.

## Run It Yourself

The topology, the startup configs from this run with BFD saved in, and the failure script are the [public lab](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/dual-isp-bgp-edge-cisco-juniper). Deploy it with containerlab on your own Linux host.

## Concepts Demonstrated

- Design validation: a dual-ISP edge design proved on each vendor's own CLI before any circuit is ordered
- Outbound and inbound path preference with local preference and AS-path prepending
- Why a failure that keeps the link up costs as long as the BGP hold timer, and what BFD changes
- BFD interop between Cisco IOL and FRR, and the echo-mode default that slows it

## Vendors Used

- Cisco IOL 17.12.1 (edge to ISP A), your own image, uploaded once to your lab VM
- Juniper vJunos router 26.2R1.7 (edge to ISP B), your own image, uploaded once to your lab VM
- Arista cEOS 4.36.1F (core), your own image, uploaded once to your lab VM
- FRR 10.7.1 (ISP A, ISP B and the internet), a public image
- Linux hosts (network-multitool), a public image

## Difficulty

⭐⭐⭐ Advanced

## Variations to Try

- "Fail the Juniper edge itself instead of the ISP A circuit and time the outage"
- "Set the BGP hold timer to 9 seconds instead of adding BFD and run the same failure"
- "Fail ISP A with 30% loss instead of 100% and show whether BFD flaps the session"
- "Move the primary path to ISP B and show the traceroute and the failover again"

## Related Resources

- [The walkthrough: test BGP failover with two ISPs before you build it](https://www.netpilot.io/blog/dual-isp-bgp-failover-design-test)
- [Watch the run](https://www.youtube.com/watch?v=8GpKEN1sfLU)
- [Run it yourself: the dual-ISP BGP edge lab on Cisco, Juniper, Arista and FRR](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/dual-isp-bgp-edge-cisco-juniper)
- [Network change and design validation with NetPilot](https://www.netpilot.io/network-change-validation)
