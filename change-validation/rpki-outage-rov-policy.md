# RPKI Outage: Test Your FRR ROV Policy When Invalid BGP Routes Come Back

In the RPKI outage of 18 November, one certificate went live 15 minutes early, and thousands of BGP routes that RPKI had marked Invalid came back. Rebuild what an FRR edge router saw, replay the outage under both common ROV policies, and test a backup RTR cache before you change your own.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?utm_source=github&utm_medium=organic&utm_campaign=2026-12-news-rpki-outage&prompt=On%2018%20November%20the%20RIPE%20NCC%20published%20its%20renewed%20RPKI%20trust%20anchor%20certificate%20about%2015%20minutes%20before%20it%20became%20valid.%20Cloudflare%20and%20the%20RIPE%20NCC%20say%20some%20validators%20rejected%20it%2C%20everything%20under%20RIPE%20dropped%20out%20of%20validation%2C%20thousands%20of%20Invalid%20prefixes%20became%20visible%20again%20and%20some%20Valid%20prefixes%20disappeared%20for%20networks%20that%20drop%20NotFound.%20Recreate%20what%20an%20edge%20router%20saw.%20Build%20an%20FRR%20edge%20router%20with%20route%20origin%20validation%20against%20an%20RTR%20cache%20%28StayRTR%20serving%20a%20ROA%20file%20you%20can%20edit%29%2C%20and%20two%20upstream%20FRR%20routers.%20Upstream%20A%20announces%20a%20customer%20prefix%20203.0.113.0%2F24%20from%20AS%2064500%2C%20which%20has%20a%20ROA%20with%20maxLength%2024.%20Upstream%20B%20announces%20203.0.113.0%2F25%20from%20AS%2064666%2C%20a%20hijack.%20Add%20one%20more%20prefix%20with%20no%20ROA.%20Put%20a%20Linux%20host%20behind%20the%20edge%20and%20a%20server%20at%20203.0.113.10%20behind%20each%20upstream%20that%20answers%20with%20its%20own%20name.%20Apply%20the%20policy%20most%20operators%20run%3A%20drop%20Invalid%2C%20accept%20Valid%20and%20NotFound.%20Show%20the%20RPKI%20state%20of%20each%20prefix%2C%20the%20BGP%20table%20and%20which%20server%20the%20host%20reaches.), or paste it:

> On 18 November the RIPE NCC published its renewed RPKI trust anchor certificate about 15 minutes before it became valid. Cloudflare and the RIPE NCC say some validators rejected it, everything under RIPE dropped out of validation, thousands of Invalid prefixes became visible again and some Valid prefixes disappeared for networks that drop NotFound. Recreate what an edge router saw. Build an FRR edge router with route origin validation against an RTR cache (StayRTR serving a ROA file you can edit), and two upstream FRR routers. Upstream A announces a customer prefix 203.0.113.0/24 from AS 64500, which has a ROA with maxLength 24. Upstream B announces 203.0.113.0/25 from AS 64666, a hijack. Add one more prefix with no ROA. Put a Linux host behind the edge and a server at 203.0.113.10 behind each upstream that answers with its own name. Apply the policy most operators run: drop Invalid, accept Valid and NotFound. Show the RPKI state of each prefix, the BGP table and which server the host reaches.

Then, once the baseline is in:

> Now recreate the outage: the RTR cache loses every ROA under the RIPE trust anchor, including the customer's. After the cache changes, refresh the edge's inbound policy so it runs again. Show the RPKI state of each prefix again, the BGP table and which server the host reaches. Then switch the edge to the strict policy, drop Invalid and NotFound, and show the same three things.

Then make it hold:

> Now make it hold: put back the ROAs, add a second RTR cache with the full ROA list as a backup, go back to dropping Invalid only, and run the outage again on the first cache. Show the same three things. Then take the first cache out of service, let the edge fail over to the backup, and show the same three things again. Give me the config lines for the change ticket.

## What You'll Build

![RPKI outage lab: PC1 (10.10.10.10) on EDGE, an FRR edge router in AS 65000 with route origin validation. EDGE links to UPSTREAM-A (FRR, AS 64500, 203.0.113.0/24 with a ROA and 198.51.100.0/24 with none) and its server SRV-A, and to UPSTREAM-B (FRR, AS 64666, the hijack 203.0.113.0/25) and its server SRV-B, both servers at 203.0.113.10. EDGE links to RPKI-CACHE (StayRTR, 10.99.0.2) and to the backup RPKI-CACHE-2 (StayRTR, 10.99.0.6)](images/rpki-outage-rov-policy.png)

- 3 FRR routers: an edge in AS 65000 with route origin validation, and two upstreams
- 2 RTR caches (StayRTR) serving a ROA file you edit to replay the outage
- 1 Linux host behind the edge and 2 web servers at the same address, one legitimate and one behind the hijacker
- The outage replayed by removing every ROA under the RIPE trust anchor, under both policies

## Concepts Demonstrated

- Route origin validation on FRR: an RTR session to a cache and the Valid, Invalid and NotFound state of each prefix
- Why dropping Invalid fails open in an outage like this one: the hijack /25 turns NotFound and longest match takes the traffic
- Why dropping NotFound fails closed: the customer's Valid /24 disappears with the hijack
- Why FRR needs a soft inbound clear after the cache changes before the policy runs again
- A backup RTR cache and the config lines for the change ticket

## What the Recorded Run Showed

- Baseline, drop Invalid: 203.0.113.0/24 Valid and installed, 198.51.100.0/24 NotFound, the /25 Invalid and filtered, PC1 reaches SRV-A.
- RIPE ROAs gone, drop Invalid: every prefix NotFound, the /25 installed as best, PC1 reaches SRV-B 3 of 3: the Invalid route came back.
- RIPE ROAs gone, strict: every upstream route filtered, PC1 0 of 3 with Destination Net Unreachable.
- FRR re-marked the RPKI state when the cache changed but ran the inbound policy again only after `clear bgp ipv4 unicast * soft in`.
- Backup cache: FRR refused a second cache at the same preference in a local probe on FRR 10.3.1, so the backup went in at preference 2 (the run's FRR was 10.7.1). In this lab the edge did not move to the backup by itself in more than 12 minutes after the first cache stopped. `rpki reset` moved it in 5 seconds or less, and after a soft inbound refresh the /25 was Invalid and filtered again.

The change ticket from the run:

```
rpki
 rpki polling_period 10
 rpki retry_interval 5
 rpki cache tcp 10.99.0.2 3323 preference 1
 rpki cache tcp 10.99.0.6 3323 preference 2
exit
no route-map RPKI-IN deny 15
```

Cloudflare's advice after the outage, written with the RIPE NCC: keep accepting NotFound and stop carrying RPKI state in BGP communities. It adds that different validator software could help.

## Vendors Used

- FRR 10.7.1 (the edge and both upstreams)
- StayRTR (the RTR caches)
- Linux hosts (network-multitool)

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Give the hijack /25 the right origin but a ROA with maxLength 24, and show its state before and during the outage"
- "Run Routinator as the second cache instead of StayRTR and replay the outage on the first"
- "Mark the RPKI state in a community on the upstream and show what happens to it during the outage"
- "Add IPv6: a customer /48 with a ROA and a hijack /49, and replay the outage for both families"

## Related Resources

- [RPKI outage: when Invalid BGP routes came back, rebuilt on FRR](https://www.netpilot.io/blog/rpki-outage-invalid-routes-came-back?utm_source=github&utm_medium=organic&utm_campaign=2026-12-news-rpki-outage): the run, the outputs and the config lines
- Run it yourself: [rpki-outage-rov-policy](https://github.com/netpilot-labs/network-labs/tree/main/frr/rpki-outage-rov-policy) in network-labs
<!-- PUBLISH STEP (desk#657, stage 8): add this line at the top of this list once the video is live, with its URL:
- [Video: RPKI Outage: When Invalid BGP Routes Came Back (FRR Lab)](https://youtu.be/VIDEO_ID)
-->
- [BGP Policy Change Validation](bgp-policy-change.md)
- [Azure Outage: Test the Cisco IP SLA Check That Never Fails Over](azure-outage-health-check.md)
- [Cloudflare and the RIPE NCC: BGP during the RPKI outage](https://blog.cloudflare.com/bgp-during-rpki-outage)
- [RFC 6811: BGP Prefix Origin Validation](https://www.rfc-editor.org/rfc/rfc6811)
- [FRR documentation: RPKI](https://docs.frrouting.org/en/latest/bgp.html#prefix-origin-validation-using-rpki)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?utm_source=github&utm_medium=organic&utm_campaign=2026-12-news-rpki-outage&prompt=On%2018%20November%20the%20RIPE%20NCC%20published%20its%20renewed%20RPKI%20trust%20anchor%20certificate%20about%2015%20minutes%20before%20it%20became%20valid.%20Cloudflare%20and%20the%20RIPE%20NCC%20say%20some%20validators%20rejected%20it%2C%20everything%20under%20RIPE%20dropped%20out%20of%20validation%2C%20thousands%20of%20Invalid%20prefixes%20became%20visible%20again%20and%20some%20Valid%20prefixes%20disappeared%20for%20networks%20that%20drop%20NotFound.%20Recreate%20what%20an%20edge%20router%20saw.%20Build%20an%20FRR%20edge%20router%20with%20route%20origin%20validation%20against%20an%20RTR%20cache%20%28StayRTR%20serving%20a%20ROA%20file%20you%20can%20edit%29%2C%20and%20two%20upstream%20FRR%20routers.%20Upstream%20A%20announces%20a%20customer%20prefix%20203.0.113.0%2F24%20from%20AS%2064500%2C%20which%20has%20a%20ROA%20with%20maxLength%2024.%20Upstream%20B%20announces%20203.0.113.0%2F25%20from%20AS%2064666%2C%20a%20hijack.%20Add%20one%20more%20prefix%20with%20no%20ROA.%20Put%20a%20Linux%20host%20behind%20the%20edge%20and%20a%20server%20at%20203.0.113.10%20behind%20each%20upstream%20that%20answers%20with%20its%20own%20name.%20Apply%20the%20policy%20most%20operators%20run%3A%20drop%20Invalid%2C%20accept%20Valid%20and%20NotFound.%20Show%20the%20RPKI%20state%20of%20each%20prefix%2C%20the%20BGP%20table%20and%20which%20server%20the%20host%20reaches.)
