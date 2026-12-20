# Azure Outage DNS Timeouts: Test a Cisco Branch Router With One Flaky Resolver

The Azure outage of 14 December was a DNS incident: resolvers in West Europe answered only some of the time. Recreate what a branch office saw on a Cisco router, then add a second resolver and a shorter timeout and time the same lookups again.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=During%20the%20Azure%20outage%20on%2014%20December%2C%20Microsoft%20says%20DNS%20resolvers%20in%20West%20Europe%20became%20intermittently%20unavailable%20and%20lookups%20timed%20out%2C%20though%20a%20retry%20could%20succeed.%20Recreate%20what%20a%20branch%20office%20saw.%20Build%20a%20Cisco%20branch%20router%20with%20an%20office%20PC%20behind%20it%2C%20and%20two%20Linux%20DNS%20resolvers%20upstream%20that%20both%20answer%20for%20the%20same%20test%20names.%20The%20router%20forwards%20the%20office%27s%20DNS%20to%20the%20first%20resolver%20only.%20Then%20make%20the%20first%20resolver%20drop%20about%20half%20of%20the%20DNS%20queries%20it%20gets%2C%20the%20way%20an%20unhealthy%20resolver%20behaves.%20From%20the%20office%20PC%2C%20run%2020%20lookups%20and%20show%20me%20how%20many%20fail%20and%20how%20long%20each%20one%20takes.%20Do%20not%20fix%20it%20yet.), or paste it:

> During the Azure outage on 14 December, Microsoft says DNS resolvers in West Europe became intermittently unavailable and lookups timed out, though a retry could succeed. Recreate what a branch office saw. Build a Cisco branch router with an office PC behind it, and two Linux DNS resolvers upstream that both answer for the same test names. The router forwards the office's DNS to the first resolver only. Then make the first resolver drop about half of the DNS queries it gets, the way an unhealthy resolver behaves. From the office PC, run 20 lookups and show me how many fail and how long each one takes. Do not fix it yet.

Then, once you have seen the failures:

> Now add the second resolver to the router, shorten the DNS timeout so one lost query does not hold a lookup for long, keep the first resolver flaky, and run the same 20 lookups again with their times. Then give me the config lines for the change ticket.

## What You'll Build

![Azure outage DNS lab: OFFICE-PC (10.0.10.10) links to BR-RTR, a Cisco IOS branch router (10.0.10.1). BR-RTR links to RESOLVER-1 (10.0.1.53), the only DNS forwarder, which drops about half of its queries, and to RESOLVER-2 (10.0.2.53), which gives the same answers and is unused](images/azure-outage-dns-timeouts.png)

- 1 Cisco IOL branch router that answers the office's DNS and forwards it upstream
- 1 office PC that runs 20 timed lookups
- 2 Linux DNS resolvers (dnsmasq) that answer the same test names
- A flaky first resolver: a firewall rule drops about half of the DNS queries it gets

## Concepts Demonstrated

- Why a resolver that answers only some of the time stalls every lookup that hits it for the full timeout
- How a Cisco router acts as the office's DNS server and forwarder (`ip dns server`, `ip name-server`)
- A second upstream resolver and a shorter `ip domain timeout`, tested with the first resolver still failing
- Timing each lookup before and after the change, so the change ticket carries numbers

## What the Recorded Run Showed

With one flaky resolver, 6 of 20 lookups failed, each after the PC's full 5.02 second wait, and 3 more worked only after 2 to 4 seconds. Resolver 1 dropped 19 of 38 queries. After the change (`ip name-server 10.0.2.53` and `ip domain timeout 1`), with resolver 1 still flaky, 0 of 20 failed, 16 of 20 came back in about 15 ms, and the slowest took 4.02 seconds.

## Vendors Used

- Cisco IOL (the branch router)
- Linux hosts (network-multitool with dnsmasq)

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Make both resolvers drop half of their queries and run the 20 lookups again"
- "Try ip domain timeout 2 and 3 and give me a table of failures and the slowest lookup for each"
- "Point the office PC at both resolvers directly instead of the router and compare"
- "Make resolver 1 answer every query but 3 seconds late instead of dropping them"

## Related Resources

<!-- PUBLISH STEP (desk#612, stage 8): add the video line here once it is live:
- [Video: Azure Outage: Why DNS Timed Out at the Branch (Cisco Fix)](https://youtu.be/sFBrvAycwN8)
-->
<!-- PUBLISH STEP (desk#612, stage 8): add the post line here once it is live:
- [Azure outage: why DNS timed out at the branch](https://www.netpilot.io/blog/azure-outage-dns-timeouts): the run, the outputs and the config lines
-->
- Run it yourself: [azure-outage-dns-timeouts](https://github.com/netpilot-labs/network-labs/tree/main/cisco/azure-outage-dns-timeouts) in network-labs
- [Azure Outage: Test the Cisco IP SLA Check That Never Fails Over](azure-outage-health-check.md)
- [Ping Works, the Name Does Not: a DNS Resolver Fault on Linux](../troubleshooting/dns-fails-ping-works-wrong-resolver.md)
- [NetPilot network change validation](https://www.netpilot.io/network-change-validation)
- [Microsoft: Azure status history](https://azure.status.microsoft/en-us/status/history/)
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=During%20the%20Azure%20outage%20on%2014%20December%2C%20Microsoft%20says%20DNS%20resolvers%20in%20West%20Europe%20became%20intermittently%20unavailable%20and%20lookups%20timed%20out%2C%20though%20a%20retry%20could%20succeed.%20Recreate%20what%20a%20branch%20office%20saw.%20Build%20a%20Cisco%20branch%20router%20with%20an%20office%20PC%20behind%20it%2C%20and%20two%20Linux%20DNS%20resolvers%20upstream%20that%20both%20answer%20for%20the%20same%20test%20names.%20The%20router%20forwards%20the%20office%27s%20DNS%20to%20the%20first%20resolver%20only.%20Then%20make%20the%20first%20resolver%20drop%20about%20half%20of%20the%20DNS%20queries%20it%20gets%2C%20the%20way%20an%20unhealthy%20resolver%20behaves.%20From%20the%20office%20PC%2C%20run%2020%20lookups%20and%20show%20me%20how%20many%20fail%20and%20how%20long%20each%20one%20takes.%20Do%20not%20fix%20it%20yet.)
