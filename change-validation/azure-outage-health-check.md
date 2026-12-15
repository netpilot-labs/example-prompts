# Azure Outage: Test the Cisco IP SLA Check That Never Fails Over

The Azure outage, seen from your own edge router: the server answers ping, the service never answers, and the router stays on the dead region. Then change the check and time a real failover.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=During%20the%20Azure%20outage%2C%20storage%20stopped%20answering%20while%20the%20network%20around%20it%20stayed%20up.%20Recreate%20what%20a%20customer%27s%20edge%20router%20saw.%20Build%20a%20Cisco%20router%20with%20an%20office%20PC%20behind%20it%20and%20two%20Linux%20web%20servers%20standing%20in%20for%20the%20primary%20and%20the%20backup%20cloud%20region%2C%20both%20serving%20the%20same%20address.%20The%20router%20uses%20the%20primary%2C%20checks%20it%20with%20an%20IP%20SLA%20ping%20every%20few%20seconds%2C%20and%20fails%20over%20to%20the%20backup%20if%20the%20check%20fails.%20Then%20freeze%20the%20web%20service%20on%20the%20primary%20so%20the%20server%20still%20answers%20ping%20but%20never%20answers%20a%20request.%20Show%20me%20what%20the%20office%20PC%20gets%20and%20whether%20the%20router%20fails%20over.%20Do%20not%20fix%20it%20yet.), or paste it:

> During the Azure outage, storage stopped answering while the network around it stayed up. Recreate what a customer's edge router saw. Build a Cisco router with an office PC behind it and two Linux web servers standing in for the primary and the backup cloud region, both serving the same address. The router uses the primary, checks it with an IP SLA ping every few seconds, and fails over to the backup if the check fails. Then freeze the web service on the primary so the server still answers ping but never answers a request. Show me what the office PC gets and whether the router fails over. Do not fix it yet.

Then, once you have seen it miss:

> Now make the health check request the page itself instead of pinging, keep the primary frozen, and time how long until the office PC is back on the backup region. Then give me the config lines for the change ticket.

And the one that gives you a real number:

> Now prove it on a fresh failure. Unfreeze the primary, wait until the router moves the office PC back to it, then freeze it again without touching the router, and time how long until the PC is on the backup region.

## What You'll Build

![office-pc links to edge-rtr (Cisco IOS). edge-rtr links to web-primary, the primary region, and to web-backup, the backup region. Both servers answer on 203.0.113.10](images/azure-outage-health-check.png)

- 1 Cisco IOL edge router with an IP SLA ping check every 3 seconds, a tracked route to the primary and a floating static route to the backup
- 1 office PC
- 2 Linux web servers on the same address, standing in for the primary and the backup cloud region
- A frozen web service on the primary: the server still answers ping and never answers a request

## Concepts Demonstrated

- Why an ICMP check stays up when the service behind it is dead, and why a TCP connect check does too
- An IP SLA HTTP check that requests the page itself
- Pinning the check to the primary with local policy routing, so it never tests the backup by mistake
- Timing a failover on a fresh failure, instead of on the config change that fixed it

## What the Recorded Run Showed

With the ping check, the office PC got 12 of 12 ping replies and 0 of 6 pages, the track stayed up with no changes, and the healthy backup was never used. With the page check, a fresh freeze moved the office PC to the backup in 27.22 seconds with nobody touching the router. That is one sample: Cisco IOS refuses an HTTP check more often than every 60 seconds, so from the timings expect roughly 9 to 69 seconds.

## Vendors Used

- Cisco IOL (the edge router)
- Linux hosts (network-multitool)

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Run the freeze three more times at different points in the 60-second cycle and give me the measured worst case"
- "Replace the static routes with BGP to both regions and repeat the freeze"
- "Use a TCP connect check instead of HTTP and show me what it says while the service is frozen"
- "Add a second office PC and keep one application on the primary while the other fails over"

## Related Resources

- [Video: the whole run in five minutes](https://www.youtube.com/watch?v=TpZFzT-mWXg)
- [Azure outage: why your router's ping check never failed over](https://www.netpilot.io/blog/azure-outage-ip-sla-health-check): the run, the outputs and the config lines
- Run it yourself: [azure-outage-ip-sla](https://github.com/netpilot-labs/network-labs/tree/main/cisco/azure-outage-ip-sla) in network-labs
- [Dual-ISP BGP Edge Failover Test](../multi-vendor/dual-isp-bgp-edge-failover-test.md)
- [Router Swap Flood Rehearsal](router-swap-flood-rehearsal.md)
- [NetPilot network change validation](https://www.netpilot.io/network-change-validation)
- [Microsoft: Azure status history](https://azure.status.microsoft/en-us/status/history/)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=During%20the%20Azure%20outage%2C%20storage%20stopped%20answering%20while%20the%20network%20around%20it%20stayed%20up.%20Recreate%20what%20a%20customer%27s%20edge%20router%20saw.%20Build%20a%20Cisco%20router%20with%20an%20office%20PC%20behind%20it%20and%20two%20Linux%20web%20servers%20standing%20in%20for%20the%20primary%20and%20the%20backup%20cloud%20region%2C%20both%20serving%20the%20same%20address.%20The%20router%20uses%20the%20primary%2C%20checks%20it%20with%20an%20IP%20SLA%20ping%20every%20few%20seconds%2C%20and%20fails%20over%20to%20the%20backup%20if%20the%20check%20fails.%20Then%20freeze%20the%20web%20service%20on%20the%20primary%20so%20the%20server%20still%20answers%20ping%20but%20never%20answers%20a%20request.%20Show%20me%20what%20the%20office%20PC%20gets%20and%20whether%20the%20router%20fails%20over.%20Do%20not%20fix%20it%20yet.)
