# Validate a Cisco BGP Change on Your Team's Shared Lab Before the Window

Rebuild the lab your team saved, rehearse Saturday's change on Cisco and Arista, and take the verdict and the config lines into the change ticket.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=Rebuild%20branch-edge-baseline-01%20from%20our%20Team%20labs%20in%20my%20VM.%20If%20the%20team%20has%20no%20lab%20by%20that%20name%2C%20build%20it%3A%20Cisco%20EDGE-RTR-01%20in%20AS%2065010%20peers%20eBGP%20with%20Arista%20ISP-RTR-01%20in%20AS%2064500%20on%20100.64.0.0%2F30%2C%20runs%20OSPF%20area%200%20to%20Arista%20CORE-SW-01%20and%20sends%20it%20a%20default%20route%2C%20and%20advertises%20the%20user%20VLAN%2010.10.10.0%2F24%20where%20PC-01%20sits.%20INET-SRV-01%20sits%20at%20203.0.113.10%20behind%20the%20ISP.%20Then%20validate%20change%20CHG-2041%20before%20Saturday%27s%20window%3A%20on%20EDGE-RTR-01%2C%20advertise%20only%20our%20site%20summary%2010.10.0.0%2F16%20to%20the%20ISP%2C%20with%20an%20outbound%20prefix-list%20on%20the%20eBGP%20session%20to%20ISP-RTR-01.%20Run%20the%20pre-checks%20first%20%28the%20BGP%20session%2C%20the%20OSPF%20adjacency%2C%20the%20default%20route%20on%20CORE-SW-01%2C%20PC-01%20to%20INET-SRV-01%20by%20ping%20and%20HTTP%29%2C%20then%20apply%20the%20change%20while%20PC-01%20pings%20INET-SRV-01%20and%20count%20the%20lost%20probes.%20Run%20the%20same%20checks%20again%20and%20tell%20me%20if%20it%20is%20safe%20for%20the%20window.%20If%20anything%20breaks%2C%20show%20me%20what%2C%20fix%20it%2C%20and%20give%20me%20the%20final%20config%20lines%20for%20the%20change%20ticket.), or paste it:

> Rebuild branch-edge-baseline-01 from our Team labs in my VM. If the team has no lab by that name, build it: Cisco EDGE-RTR-01 in AS 65010 peers eBGP with Arista ISP-RTR-01 in AS 64500 on 100.64.0.0/30, runs OSPF area 0 to Arista CORE-SW-01 and sends it a default route, and advertises the user VLAN 10.10.10.0/24 where PC-01 sits. INET-SRV-01 sits at 203.0.113.10 behind the ISP. Then validate change CHG-2041 before Saturday's window: on EDGE-RTR-01, advertise only our site summary 10.10.0.0/16 to the ISP, with an outbound prefix-list on the eBGP session to ISP-RTR-01. Run the pre-checks first (the BGP session, the OSPF adjacency, the default route on CORE-SW-01, PC-01 to INET-SRV-01 by ping and HTTP), then apply the change while PC-01 pings INET-SRV-01 and count the lost probes. Run the same checks again and tell me if it is safe for the window. If anything breaks, show me what, fix it, and give me the final config lines for the change ticket.

Your team keeps a different lab? Swap in its name from Lab Library → Team labs, and the change from your ticket.

## What You'll Build

![The branch-edge lab in the NetPilot lab viewer: EDGE-RTR-01 (Cisco IOL) links to ISP-RTR-01 (Arista cEOS) on eBGP and to CORE-SW-01 (Arista cEOS) on OSPF. PC-01 (Linux) hangs off CORE-SW-01 and INET-SRV-01 (Linux) off ISP-RTR-01](images/validate-a-change-on-the-team-lab.png)

- Your team's saved lab rebuilt in your own VM from Team labs, or built from the description when the team has none
- 1 Cisco IOL edge router (AS 65010), 2 Arista cEOS devices (the ISP router in AS 64500 and the core switch), 2 Linux hosts
- eBGP to the ISP, OSPF area 0 to the core with a default route, the user VLAN 10.10.10.0/24
- The change: an outbound prefix-list so only the site summary 10.10.0.0/16 goes to the ISP
- Pre-checks and post-checks on the same five tests, a ping stream counting lost probes through the change, and a verdict for the window

## Concepts Demonstrated

- Rehearsing a change on a lab of your own design on real vendor images, before the maintenance window
- Pre-checks and post-checks as one repeatable list, so "safe" means the same tests passed before and after
- Why the order of BGP policy steps matters: a summary that is not advertised yet plus a filter that already dropped the specific route leaves the ISP with nothing
- One saved lab the whole team rebuilds, instead of a lab that lives on one engineer's laptop

## What the Recorded Run Showed

The agent found branch-edge-baseline-01 in Team labs, copied it into the account's own labs and rebuilt it. All 5 pre-checks passed. Applied as one batch, the change cut the site off: EDGE-RTR-01 advertised 0 prefixes to the ISP, PC-01 lost 146 of 450 probes to INET-SRV-01 and the longest gap was 30.6 s. IOS builds the 10.10.0.0/16 summary on its 30-second aggregate timer, and the /24 permit was already gone. The agent rolled back (0 of 300 probes lost), then applied the change in two steps with a gate between them: add the /16 permit and the aggregate, wait until the ISP is sent only 10.10.0.0/16, then remove the /24 permit. 0 of 600 probes lost, all 5 post-checks passed and the eBGP session never reset. The verdict: safe for the window only in the two-step order, with the step 1 and step 2 config lines and the backout for the ticket. What a lab cannot tell you was named too: whether the real ISP accepts the /16.

Once the change is validated, share the lab back from Lab Library (the lab's menu → Share): the dialog names the revision, and later edits stay private until you share again.

## Vendors Used

- Cisco IOL (EDGE-RTR-01)
- Arista cEOS (ISP-RTR-01, CORE-SW-01)
- Linux hosts (PC-01, INET-SRV-01)

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Do the same change in two steps with a gate between them, and count the lost probes in each step"
- "Add a second ISP router in AS 64501 and check the summary goes out to both"
- "Roll the change back and prove every pre-check passes again"
- "Write the change ticket's rollback plan from the config you applied"

## Related Resources

- [NetPilot network change validation](https://www.netpilot.io/network-change-validation)
- [BGP Policy Change Validation](bgp-policy-change.md)
- [Change Validation Workflow](change-validation-workflow.md)
- [RFC 4271, section 9.2.2.2: Aggregating Routing Information](https://www.rfc-editor.org/rfc/rfc4271#section-9.2.2.2)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=Rebuild%20branch-edge-baseline-01%20from%20our%20Team%20labs%20in%20my%20VM.%20If%20the%20team%20has%20no%20lab%20by%20that%20name%2C%20build%20it%3A%20Cisco%20EDGE-RTR-01%20in%20AS%2065010%20peers%20eBGP%20with%20Arista%20ISP-RTR-01%20in%20AS%2064500%20on%20100.64.0.0%2F30%2C%20runs%20OSPF%20area%200%20to%20Arista%20CORE-SW-01%20and%20sends%20it%20a%20default%20route%2C%20and%20advertises%20the%20user%20VLAN%2010.10.10.0%2F24%20where%20PC-01%20sits.%20INET-SRV-01%20sits%20at%20203.0.113.10%20behind%20the%20ISP.%20Then%20validate%20change%20CHG-2041%20before%20Saturday%27s%20window%3A%20on%20EDGE-RTR-01%2C%20advertise%20only%20our%20site%20summary%2010.10.0.0%2F16%20to%20the%20ISP%2C%20with%20an%20outbound%20prefix-list%20on%20the%20eBGP%20session%20to%20ISP-RTR-01.%20Run%20the%20pre-checks%20first%20%28the%20BGP%20session%2C%20the%20OSPF%20adjacency%2C%20the%20default%20route%20on%20CORE-SW-01%2C%20PC-01%20to%20INET-SRV-01%20by%20ping%20and%20HTTP%29%2C%20then%20apply%20the%20change%20while%20PC-01%20pings%20INET-SRV-01%20and%20count%20the%20lost%20probes.%20Run%20the%20same%20checks%20again%20and%20tell%20me%20if%20it%20is%20safe%20for%20the%20window.%20If%20anything%20breaks%2C%20show%20me%20what%2C%20fix%20it%2C%20and%20give%20me%20the%20final%20config%20lines%20for%20the%20change%20ticket.)
