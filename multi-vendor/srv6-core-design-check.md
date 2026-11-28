# SRv6 Core Design Check: Cisco XRd and Juniper vJunos PEs over a Nokia Core, Link Failure Tested

State your SRv6 core design in plain words, and NetPilot builds it on real Cisco, Juniper and Nokia CLIs, checks the locators and the L3VPN over SRv6 on each router, then fails the primary core link and shows the VPN moving to the backup path.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=Here%27s%20our%20SRv6%20core%20design.%20Two%20PE%20routers%2C%20a%20Cisco%20XRd%20and%20a%20Juniper%20vJunos%2C%20and%20two%20Nokia%20SR%20Linux%20core%20routers%20between%20them%2C%20with%20each%20PE%20linked%20to%20both%20core%20routers.%20IS-IS%20underlay%2C%20SRv6%20micro-SID%20locators%2C%20and%20one%20customer%20L3VPN%20over%20SRv6%20between%20the%20two%20PEs%20with%20a%20Linux%20host%20at%20each%20site.%20Build%20it%2C%20show%20me%20on%20each%20router%27s%20CLI%20that%20it%20works%2C%20then%20fail%20the%20primary%20core%20link%20and%20show%20me%20the%20VPN%20traffic%20moves%20to%20the%20backup%20path.), or paste it:

> Here's our SRv6 core design. Two PE routers, a Cisco XRd and a Juniper vJunos, and two Nokia SR Linux core routers between them, with each PE linked to both core routers. IS-IS underlay, SRv6 micro-SID locators, and one customer L3VPN over SRv6 between the two PEs with a Linux host at each site. Build it, show me on each router's CLI that it works, then fail the primary core link and show me the VPN traffic moves to the backup path.

The prompt gives no IP plan, locators or SIDs. The agent picks them and tells you what it chose.

## What You'll Build

![PC-A links to PE1 (Cisco XRd, locator fcbb:bb00:1::/48) in VRF CUST-A. PE1 links to C1 (Nokia SR Linux, primary, metric 10) and C2 (Nokia SR Linux, backup, metric 20). C1 and C2 both link to PE2 (Juniper vJunos, locator fcbb:bb00:2::/48), and PC-B links to PE2 in VRF CUST-A](images/srv6-core-design-check.png)

- A Cisco XRd PE and a Juniper vJunos PE, each with an SRv6 micro-SID locator
- Two Nokia SR Linux core routers, each PE linked to both, IS-IS underneath
- One customer L3VPN over SRv6 between the two sites, with a Linux host at each end
- The primary core link failed on both ends with a 5-per-second ping running

## What Came Back

On our run, recorded on 2026-11-28:

- The agent chose the plan itself: IS-IS level 2 with the primary links at metric 10 and the backup links at 20, micro-SID locators fcbb:bb00:1::/48 on the Cisco PE and fcbb:bb00:2::/48 on the Juniper PE, and iBGP VPNv4 between the PE loopbacks over IPv6.
- It checked what each image can do. Nokia SR Linux has no SRv6 on this image, so the two core routers carry the SRv6 traffic as plain IPv6: they install the PE locators as IS-IS routes and forward the encapsulated packets.
- Junos refused the first SRv6 commit, because `micro-sid` cannot sit next to `block-length` on a locator. The agent removed that line, ran `commit check` again and applied it.
- The VPN answered 10/10 each way between the sites, each PE carrying the other vendor's SRv6 service SID.
- With the primary link PE1 to C1 shut on both ends, the VPN moved to the backup path through C2 in 0.61 s (2 of 167 probes lost at 5 a second), with the same SRv6 SIDs.

The design, the checks and the failure test took about half an hour, and every result is a show command you can run yourself on the device.

## Run It Yourself

The topology and the startup configs from this run are the [public lab](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/srv6-core-xrd-vjunos-srlinux). Deploy it with containerlab on your own Linux host.

## Concepts Demonstrated

- Design validation: a mixed-vendor SRv6 core proved on each vendor's own CLI before anything is ordered
- SRv6 micro-SID locators and the VPN's own SID (uDT4) on two vendors
- Transit routers that only route IPv6 inside an SRv6 core
- How fast an IS-IS core moves an SRv6 VPN to the backup path after a link failure

## Vendors Used

- Cisco XRd control plane 26.2.1 (PE at site A), your own image, uploaded once to your lab VM
- Juniper vJunos router 26.2R1.7 (PE at site B), your own image, uploaded once to your lab VM
- Nokia SR Linux 25.10.1 (the two core routers), a public image
- Linux hosts (network-multitool), a public image

## Difficulty

⭐⭐⭐ Advanced

## Variations to Try

- "Add a second customer VRF and show both VPNs using their own SRv6 SIDs"
- "Fail the C1 core router itself instead of one link and time the outage"
- "Restore the primary link and measure how long traffic takes to move back"
- "Replace one Nokia core router with an SRv6-capable router and show the uA SIDs on it"

## Related Resources

- [The walkthrough: prove an SRv6 core design before you build it](https://www.netpilot.io/blog/srv6-core-design-before-you-build)
- [Watch the run](https://www.youtube.com/watch?v=DK4G5aHJ-54)
- [Run it yourself: the SRv6 core lab on Cisco XRd, Juniper vJunos and Nokia SR Linux](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/srv6-core-xrd-vjunos-srlinux)
- [SRv6 on FRR: segment routing over IPv6](../service-provider/srv6-segment-routing-v6.md)
- [Cisco + Juniper MPLS L3VPN Interop](cisco-juniper-mpls-l3vpn.md)
- [RFC 8986: SRv6 Network Programming](https://www.rfc-editor.org/rfc/rfc8986)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=Here%27s%20our%20SRv6%20core%20design.%20Two%20PE%20routers%2C%20a%20Cisco%20XRd%20and%20a%20Juniper%20vJunos%2C%20and%20two%20Nokia%20SR%20Linux%20core%20routers%20between%20them%2C%20with%20each%20PE%20linked%20to%20both%20core%20routers.%20IS-IS%20underlay%2C%20SRv6%20micro-SID%20locators%2C%20and%20one%20customer%20L3VPN%20over%20SRv6%20between%20the%20two%20PEs%20with%20a%20Linux%20host%20at%20each%20site.%20Build%20it%2C%20show%20me%20on%20each%20router%27s%20CLI%20that%20it%20works%2C%20then%20fail%20the%20primary%20core%20link%20and%20show%20me%20the%20VPN%20traffic%20moves%20to%20the%20backup%20path.)
