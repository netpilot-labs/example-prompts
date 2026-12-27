# RETN Ban: Prove an AS Is Out of Your BGP Paths on a Cisco Edge

The RETN ban ordered one carrier, AS 9002, out of American networks by 1 January, until, RETN and its lawyers say, a federal judge vacated the order on 17 December. Rebuild the question on Cisco IOS: shut the session, filter every path with 9002 in it, and see whether your traffic really left.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?utm_source=github&utm_medium=organic&utm_campaign=2026-12-news-retn-ban&prompt=The%20US%20order%20against%20RETN%2C%20AS%209002%2C%20would%20have%20cut%20it%20off%20from%20American%20networks.%20I%20want%20to%20know%20if%20my%20edge%20could%20do%20that.%20Build%20a%20lab%20on%20Cisco%20IOS%3A%20my%20edge%20router%20in%20AS%2064496%20peers%20with%20a%20router%20playing%20RETN%20in%20AS%209002%20and%20buys%20transit%20from%20AS%2064500.%20The%20transit%20also%20peers%20with%20AS%209002%20and%20sends%20me%20a%20default%20route%20plus%20everything%20it%20knows.%20One%20customer%2C%20203.0.113.0%2F24%20in%20AS%2064510%2C%20connects%20only%20to%20AS%209002.%20Another%2C%20198.51.100.0%2F24%20in%20AS%2064511%2C%20connects%20to%20both%20AS%209002%20and%20AS%2064500.%20Put%20a%20server%20in%20each%20customer%20and%20a%20host%20behind%20my%20edge%20in%20192.0.2.0%2F24.%20Show%20me%20the%20BGP%20table%20on%20my%20edge%2C%20every%20path%20with%209002%20in%20it%2C%20and%20a%20traceroute%20from%20the%20host%20to%20each%20server%2E), or paste it:

> The US order against RETN, AS 9002, would have cut it off from American networks. I want to know if my edge could do that. Build a lab on Cisco IOS: my edge router in AS 64496 peers with a router playing RETN in AS 9002 and buys transit from AS 64500. The transit also peers with AS 9002 and sends me a default route plus everything it knows. One customer, 203.0.113.0/24 in AS 64510, connects only to AS 9002. Another, 198.51.100.0/24 in AS 64511, connects to both AS 9002 and AS 64500. Put a server in each customer and a host behind my edge in 192.0.2.0/24. Show me the BGP table on my edge, every path with 9002 in it, and a traceroute from the host to each server.

Then close the session:

> Shut my session with AS 9002 and show me the same three things.

Then filter the AS path:

> The customer behind AS 9002 is still reached through it. On my edge, filter every path that contains AS 9002 from the transit and show me the same three things. Is my traffic off AS 9002 now?

Then make it true, and roll it back:

> Make it true: no packet I send may cross AS 9002, and the customer on both networks must keep working. Show the three things again and tell me what I lost. Then roll everything back, because the order was vacated, and prove the first paths are back.

## What You'll Build

![RETN ban lab: PC1 (192.0.2.10) on EDGE, a Cisco IOS router in AS 64496. EDGE peers with a router playing RETN in AS 9002 and buys transit from TRANSIT in AS 64500, which sends a default route and also peers with AS 9002. CUST-A (AS 64510, 203.0.113.0/24, server SRV-A) connects only to AS 9002. CUST-B (AS 64511, 198.51.100.0/24, server SRV-B) connects to both AS 9002 and TRANSIT](images/retn-ban-leave-an-as.png)

- 5 Cisco IOS routers: your edge, a router playing RETN in AS 9002, a transit and two customers
- 3 Linux hosts: one behind your edge and a server behind each customer
- One customer that only AS 9002 reaches, and one that both AS 9002 and the transit reach
- The same three checks after every change: the BGP table, every path with 9002 in it, and a traceroute to each server

The network is made up. One router plays RETN, and nothing here describes RETN's own network.

## Concepts Demonstrated

- An AS-path filter on Cisco IOS (`ip as-path access-list`, `filter-list in`) and the regular expression `_9002_`
- Why a clean BGP table is not proof: a default route from the transit carries the traffic to the same AS
- `show ip cef` as the check that names the route a packet really takes
- What refusing the default costs, and a rollback proven hop for hop

## What the Recorded Run Showed

| State of the edge | Paths with 9002 | Customer only behind AS 9002 | Customer on both |
|---|---|---|---|
| Before | 3 | through AS 9002 | through AS 9002 |
| Session shut | 1 | reached, transit then AS 9002 | through the transit |
| AS-path filter on the transit | 0 | **still through AS 9002** | through the transit |
| Default route refused | 0 | unreachable | through the transit |
| Rolled back | 3 | through AS 9002 | through AS 9002 |

The change that held, all on the edge:

```
ip as-path access-list 20 deny _9002_
ip as-path access-list 20 permit .*
ip prefix-list NO-DEFAULT seq 5 deny 0.0.0.0/0
ip prefix-list NO-DEFAULT seq 10 permit 0.0.0.0/0 le 32
router bgp 64496
 neighbor 100.64.0.2 shutdown
 address-family ipv4
  neighbor 100.64.0.6 filter-list 20 in
  neighbor 100.64.0.6 prefix-list NO-DEFAULT in
```

It covers what your edge sends. The other side chooses how its replies come back.

## Vendors Used

- Cisco IOS (Cisco IOL 17.12.1, bring your own image)
- Linux hosts (network-multitool)

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Keep the default route, and add a null route on my edge for the prefixes only AS 9002 reaches"
- "Add a second transit that does not peer with AS 9002 and take the default route from it"
- "Do the same for IPv6"
- "Run the check from the other side: which way do the replies come back?"

## Related Resources

- [Video: RETN Ban: Your BGP Filter Did Not Block AS9002 (Cisco Lab)](https://youtu.be/NYkHLc4bprw)
- [RETN ban: how to prove an AS is out of your BGP paths](https://www.netpilot.io/blog/retn-ban-as-path-filter-default-route?utm_source=github&utm_medium=organic&utm_campaign=2026-12-news-retn-ban): the run, the outputs and the config lines
- Run it yourself: [retn-ban-leave-an-as](https://github.com/netpilot-labs/network-labs/tree/main/cisco/retn-ban-leave-an-as) in network-labs
- [RPKI Outage: Test Your FRR ROV Policy When Invalid BGP Routes Come Back](rpki-outage-rov-policy.md)
- [BGP Policy Change Validation](bgp-policy-change.md)
- [RIPE Labs: What the RETN order exposes](https://labs.ripe.net/author/remco-van-mook/what-the-retn-order-exposes/)
- [RFC 4271: BGP-4](https://www.rfc-editor.org/rfc/rfc4271)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?utm_source=github&utm_medium=organic&utm_campaign=2026-12-news-retn-ban&prompt=The%20US%20order%20against%20RETN%2C%20AS%209002%2C%20would%20have%20cut%20it%20off%20from%20American%20networks.%20I%20want%20to%20know%20if%20my%20edge%20could%20do%20that.%20Build%20a%20lab%20on%20Cisco%20IOS%3A%20my%20edge%20router%20in%20AS%2064496%20peers%20with%20a%20router%20playing%20RETN%20in%20AS%209002%20and%20buys%20transit%20from%20AS%2064500.%20The%20transit%20also%20peers%20with%20AS%209002%20and%20sends%20me%20a%20default%20route%20plus%20everything%20it%20knows.%20One%20customer%2C%20203.0.113.0%2F24%20in%20AS%2064510%2C%20connects%20only%20to%20AS%209002.%20Another%2C%20198.51.100.0%2F24%20in%20AS%2064511%2C%20connects%20to%20both%20AS%209002%20and%20AS%2064500.%20Put%20a%20server%20in%20each%20customer%20and%20a%20host%20behind%20my%20edge%20in%20192.0.2.0%2F24.%20Show%20me%20the%20BGP%20table%20on%20my%20edge%2C%20every%20path%20with%209002%20in%20it%2C%20and%20a%20traceroute%20from%20the%20host%20to%20each%20server%2E)
