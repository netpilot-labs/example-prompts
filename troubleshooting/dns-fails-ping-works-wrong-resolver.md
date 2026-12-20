# Ping Works, the Name Does Not: a DNS Resolver Fault on Linux in Three Commands

Build a four-node Linux lab where the web server answers by IP address and not by name, and prove it is DNS with three commands.

## The Prompt
Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=Build%20an%20all-Linux%20lab%20named%20dns-wrong-resolver%20on%20the%20network-multitool%20image%20with%20four%20nodes%3A%20BR%2C%20CLIENT%2C%20WEB%20and%20DNS.%20BR%20is%20a%20Linux%20bridge%3A%20put%20its%20eth1%2C%20eth2%20and%20eth3%20into%20a%20bridge%20br0%20and%20bring%20br0%20up.%20Wire%20CLIENT%20eth1%20to%20BR%20eth1%2C%20WEB%20eth1%20to%20BR%20eth2%20and%20DNS%20eth1%20to%20BR%20eth3%2C%20all%20in%2010.0.0.0%2F24%3A%20CLIENT%20is%2010.0.0.10%2C%20WEB%20is%2010.0.0.80%20and%20its%20nginx%20serves%20the%20page%20%22hello%20from%20web%22%2C%20DNS%20is%2010.0.0.53%20and%20runs%20dnsmasq%20as%20the%20only%20server%20for%20the%20lab%20domain%3A%20web.lab%20is%2010.0.0.80%2C%20and%20it%20asks%20no%20upstream%20server.%20Plant%20one%20fault%3A%20CLIENT%27s%20%2Fetc%2Fresolv.conf%20says%20%22search%20lab%22%20and%20%22nameserver%2010.0.0.54%22%2C%20an%20address%20where%20nothing%20listens.%20Deploy%20it%2C%20then%20show%20me%20from%20CLIENT%3A%20ping%2010.0.0.80%2C%20curl%20http%3A%2F%2Fweb.lab%2C%20dig%20web.lab%20with%20one%20try%20and%20a%202%20second%20timeout%2C%20and%20dig%20%4010.0.0.53%20web.lab.%20Do%20not%20fix%20anything.), or paste it:

> Build an all-Linux lab named dns-wrong-resolver on the network-multitool image with four nodes: BR, CLIENT, WEB and DNS. BR is a Linux bridge: put its eth1, eth2 and eth3 into a bridge br0 and bring br0 up. Wire CLIENT eth1 to BR eth1, WEB eth1 to BR eth2 and DNS eth1 to BR eth3, all in 10.0.0.0/24: CLIENT is 10.0.0.10, WEB is 10.0.0.80 and its nginx serves the page "hello from web", DNS is 10.0.0.53 and runs dnsmasq as the only server for the lab domain: web.lab is 10.0.0.80, and it asks no upstream server. Plant one fault: CLIENT's /etc/resolv.conf says "search lab" and "nameserver 10.0.0.54", an address where nothing listens. Deploy it, then show me from CLIENT: ping 10.0.0.80, curl http://web.lab, dig web.lab with one try and a 2 second timeout, and dig @10.0.0.53 web.lab. Do not fix anything.

The prompt stops at the symptom, so the diagnosis is yours. The lab's answer key has the cause and the fix.

## What You'll Build
![CLIENT (Linux host) eth1, WEB (Linux server, nginx) eth1 and DNS (Linux server, dnsmasq) eth1 on BR (Linux bridge br0) eth1, eth2 and eth3, one LAN 10.0.0.0/24. CLIENT's resolv.conf points at 10.0.0.54, where nothing listens](images/dns-fails-ping-works-wrong-resolver.png)

- Four Linux nodes on the free network-multitool image: a bridge, a client, an nginx web server and a dnsmasq DNS server
- One LAN, 10.0.0.0/24, on a Linux bridge
- One planted fault: the client's resolver points at an address where nothing listens
- The symptom: ping to the web server's address works, `curl http://web.lab` does not

## What Came Back

On a recorded run the prompt built and deployed the lab in about three minutes and showed the symptom without changing anything. Ping from CLIENT to 10.0.0.80 answered 3 of 3. `curl http://web.lab` failed with `Could not resolve host: web.lab`. `dig web.lab` with one try timed out with `communications error to 10.0.0.54#53: timed out`. Asked directly, the DNS server answered: `dig @10.0.0.53 web.lab` returned 10.0.0.80 with the authoritative flag set.

The cause: CLIENT's `/etc/resolv.conf` sends every query to 10.0.0.54, where no server runs. Pointing it at 10.0.0.53 brings `curl http://web.lab` back with `hello from web`.

## Concepts Demonstrated

- When the address works and the name fails, the network is fine: test DNS next
- `dig` with no server asks the configured resolver and names it in its error, so the wrong address shows on screen
- `dig @10.0.0.53` asks that one server directly, which separates a broken server from a broken client setting
- The `search` line in resolv.conf turns a short name like `web` into `web.lab`, so short names fail the same way

## Vendors Used

- Linux (network-multitool: nginx, dnsmasq, dig, curl)

## Difficulty

⭐ Beginner

## Variations to Try

- "Stop dnsmasq on DNS instead and show how the dig errors change"
- "Give CLIENT two nameservers, the dead one first, and time how long each lookup takes"
- "Make dnsmasq forward everything outside the lab domain to a public resolver and show which answers come from where"

## Related Resources

- [Run it yourself: the lab files, the fix and the answer key](https://github.com/netpilot-labs/network-labs/tree/main/linux/dns-wrong-resolver)
- [IPv4 Works, IPv6 Does Not: a Dual-Stack Filter Fault on Nokia SR Linux and FRR](ipv6-fails-ipv4-works-acl-neighbor-discovery.md)
- [Cisco IOS OSPF MTU Mismatch Lab: Neighbors Stuck in EXSTART](cisco-ios-ospf-mtu-mismatch.md)
- [resolv.conf(5), the resolver configuration file](https://man7.org/linux/man-pages/man5/resolv.conf.5.html)
- [dnsmasq documentation](https://thekelleys.org.uk/dnsmasq/doc.html)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=Build%20an%20all-Linux%20lab%20named%20dns-wrong-resolver%20on%20the%20network-multitool%20image%20with%20four%20nodes%3A%20BR%2C%20CLIENT%2C%20WEB%20and%20DNS.%20BR%20is%20a%20Linux%20bridge%3A%20put%20its%20eth1%2C%20eth2%20and%20eth3%20into%20a%20bridge%20br0%20and%20bring%20br0%20up.%20Wire%20CLIENT%20eth1%20to%20BR%20eth1%2C%20WEB%20eth1%20to%20BR%20eth2%20and%20DNS%20eth1%20to%20BR%20eth3%2C%20all%20in%2010.0.0.0%2F24%3A%20CLIENT%20is%2010.0.0.10%2C%20WEB%20is%2010.0.0.80%20and%20its%20nginx%20serves%20the%20page%20%22hello%20from%20web%22%2C%20DNS%20is%2010.0.0.53%20and%20runs%20dnsmasq%20as%20the%20only%20server%20for%20the%20lab%20domain%3A%20web.lab%20is%2010.0.0.80%2C%20and%20it%20asks%20no%20upstream%20server.%20Plant%20one%20fault%3A%20CLIENT%27s%20%2Fetc%2Fresolv.conf%20says%20%22search%20lab%22%20and%20%22nameserver%2010.0.0.54%22%2C%20an%20address%20where%20nothing%20listens.%20Deploy%20it%2C%20then%20show%20me%20from%20CLIENT%3A%20ping%2010.0.0.80%2C%20curl%20http%3A%2F%2Fweb.lab%2C%20dig%20web.lab%20with%20one%20try%20and%20a%202%20second%20timeout%2C%20and%20dig%20%4010.0.0.53%20web.lab.%20Do%20not%20fix%20anything.)
