# Customer-Matched POC Demo Lab: Mirror the Prospect's Network in 2 Minutes

Describe the prospect's environment in plain English, and get a working lab on real device CLIs to run in the meeting.

## The Prompt

Copy this into [NetPilot](https://app.netpilot.io):

> Build a customer-matched POC lab for a sales demo. Topology: two Cisco IOL edge routers (EDGE1, EDGE2, AS 65000) with eBGP to a Juniper cRPD transit (TRANSIT1, AS 65100). Inside AS 65000, iBGP from both edges to an Arista cEOS route reflector (RR1) and an internal core Cisco IOL (CORE1). Pre-load production-realistic BGP policies: LOCAL_PREF 200 on TRANSIT1 inbound, AS-path prepending on the secondary path, prefix-list filtering for customer space 203.0.113.0/24. Add a Linux endpoint (DEMO-HOST) with iperf3 and tcpdump so the prospect can run throughput and packet-capture demos during the call. Tag every interface with the customer's IP addressing scheme (10.50.x.x/24 per the prospect's ask). Make the dedicated URL shareable so the prospect can SSH in directly during our demo.

## What You'll Build

- 5-device multi-vendor customer-matched topology (2 Cisco IOL edges + Juniper cRPD transit + Arista cEOS route reflector + Cisco IOL core + Linux demo host)
- Pre-loaded production-realistic BGP policies (LOCAL_PREF, AS-path prepending, prefix-list filtering)
- Customer-specific IP addressing (parameterize per prospect)
- Linux endpoint with iperf3 + tcpdump for live data-plane demos
- A lab link that opens in a browser, with no account to create

## Concepts Demonstrated

- **Customer matching:** describe the prospect's network in plain English and the agent builds it in about 2 minutes
- **One saved lab per customer:** redeploy it before each call, so every demo starts from the design you checked
- **Prospect hands-on:** the lab link turns "watch me click" into "try it yourself". Ask the agent for it: it opens that one lab for up to a day. Share it with people you trust, such as your prospect, and never send the link behind your own Lab tab
- **Agent first, CLI always there:** the agent builds and you verify by hand on each device

## Vendors Used

Cisco IOL, Juniper cRPD, Arista cEOS, Linux (iperf3 + tcpdump)

## Difficulty

⭐⭐ Intermediate: assembly of proven building blocks, customized per prospect

## Variations to Try

- Swap Cisco edges for Palo Alto PAN-OS if the prospect is firewall-focused
- Add a second DC site (Arista leaf-spine) for multi-site customer demos
- Pre-break the TRANSIT1 peer for a "come find the misconfig" challenge demo
- Add MPLS L3VPN on top of the BGP fabric if the customer runs a service-provider overlay
- Pre-load ACL patterns that match the customer's stated pain point
- Include multi-vendor QoS examples if the prospect asks about traffic engineering

## Why This Matters

Prospects lose interest faster than a traditional POC lab gets built. A sales engineer who brings the customer's own design to the next call, working, answers the architect's questions on the spot. This prompt turns that build from weeks into one copy-paste.

## Related Resources

- [NetPilot Network POC Lab](https://www.netpilot.io/poc-network-lab), dedicated landing page for this workflow
- [Blog: Best POC Lab Platforms for Sales Engineers in 2026](https://www.netpilot.io/blog/best-poc-lab-platforms-2026), tier-ranked comparison
- [NetPilot For Network Software Vendors](https://www.netpilot.io/for-software-vendors), vendor-specific vertical under the parent hub
- [Blog: Stop Testing Network Changes in Production](https://www.netpilot.io/blog/network-change-validation-sandbox), adjacent enterprise use case
- [Prospect's Cisco network with your Arista switch in it](../multi-vendor/poc-prospect-cisco-network-arista.md), an OSPF core with a live failover
- [BGP Policy Change prompt](../change-validation/bgp-policy-change.md), change-validation variant of the BGP policy scenario

## Try It

[**Open in NetPilot →**](https://app.netpilot.io)
