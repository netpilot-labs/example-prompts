# Troubleshooting Course Lab on Cisco and Arista: 3 Planted Faults, Each Proved

One prompt builds a troubleshooting course lab on Cisco and Arista routers, plants three faults as separate files and proves each one on the routers before your students ever see it.

## The Prompt
Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=I%20build%20course%20labs%20for%20a%20CCNP%20bootcamp.%20Build%20a%20troubleshooting%20lab%20on%20Cisco%20and%20Arista%20routers%3A%20OSPF%20inside%2C%20eBGP%20to%20a%20provider%2C%20two%20hosts.%20Plant%20three%20faults%2C%20easy%20to%20hard%2C%20each%20as%20its%20own%20file%20I%20can%20apply%20to%20the%20clean%20lab.%20Prove%20each%20fault%20on%20the%20routers%3A%20clean%20lab%20healthy%2C%20fault%20applied%20with%20the%20symptom%20a%20student%20sees%2C%20the%20reference%20fix%2C%20healthy%20again.%20Then%20save%20the%20package%3A%20topology%2C%20clean%20configs%2C%20the%20three%20fault%20files%2C%20the%20checks%20and%20the%20answer%20key.), or paste it:

> I build course labs for a CCNP bootcamp. Build a troubleshooting lab on Cisco and Arista routers: OSPF inside, eBGP to a provider, two hosts. Plant three faults, easy to hard, each as its own file I can apply to the clean lab. Prove each fault on the routers: clean lab healthy, fault applied with the symptom a student sees, the reference fix, healthy again. Then save the package: topology, clean configs, the three fault files, the checks and the answer key.

Then, when the blueprint changes:

> The blueprint now adds IPv6. Add IPv6 and OSPFv3 to the clean lab, keep the three faults, and prove all three again.

## What You'll Build

![PC1 (Linux host) on R1 (Cisco IOL). R1 links to R2 (Arista cEOS), R2 to EDGE (Cisco IOL, AS 65010), EDGE to ISP (Arista cEOS, AS 64500) over eBGP, and ISP to INET (Linux host, "the internet"). OSPF area 0 on R1, R2 and EDGE. Faults F1 and F3 are on R2, fault F2 on EDGE.](images/course-lab-planted-faults-cisco-arista.png)

- Two Cisco IOL routers (R1, EDGE), two Arista cEOS routers (R2, ISP) and two Linux hosts (PC1, INET)
- OSPF area 0 inside, eBGP from AS 65010 to a provider in AS 64500 that sends the default route
- Three faults, easy to hard, each a fault file and a reference fix you paste into the clean lab
- The package: topology, clean configs, the fault files, 14 checks and the answer key

## What Came Back

On a recorded run the first prompt took about 18 minutes: the lab built, the three faults planted and proved, the package saved. Each fault went through the same proof on the routers' own CLI: clean lab healthy, fault applied with the symptom a student sees, the reference fix, healthy again.

1. Easy, on the Arista R2: its link to R1 moves into OSPF area 0.0.0.1. R1 has no OSPF neighbor, and `show ip route 0.0.0.0` returns `% Network not in table`.
2. Medium, on the Cisco EDGE: the BGP `network` statement loses its mask. The session stays Established, and EDGE advertises `Total number of prefixes 0`.
3. Hard, across the two vendors: R2 falls back to OSPF network type broadcast while EDGE stays point-to-point. Every neighbor reads `FULL`, yet EDGE has no OSPF routes.

The second prompt added IPv6 and OSPFv3 and proved all three faults again in about 13 minutes. The fault files only touch IPv4, so every IPv6 check passed in every phase: a new clue for the student, IPv4 broken and IPv6 working.

## Concepts Demonstrated

- OSPF areas must match on both ends of a link for an adjacency to form
- A BGP `network` statement without a mask is classful, and BGP advertises only an exact match in the routing table
- An OSPF network-type mismatch between vendors can leave adjacencies `FULL` with no routes installed
- Proving a fault before a student sees it: healthy, broken, fixed, healthy again
- One fault file per fault, so the clean lab stays the baseline for every cohort

## Vendors Used

- Cisco IOL 17.12.1 (bring your own image, uploaded once)
- Arista cEOS 4.36.1F (bring your own image, uploaded once)
- Linux hosts

## Difficulty

⭐⭐⭐ Advanced

## Variations to Try

- "Add a fourth fault: an eBGP session that never comes up"
- "Build the IPv6 version of each fault and prove it"
- "Write a student brief for each fault, without the answer"
- "Swap the Arista routers for Juniper and prove the three faults again"

## Related Resources

- [Run it yourself: the lab files, the fault files, the checks and the answer key](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/course-lab-planted-faults-cisco-arista)
- [Watch the run](https://www.youtube.com/watch?v=uZ4NeeqMeuk)
- [The tutorial: Troubleshooting Course Labs: 3 Planted Faults, Each Proved](https://www.netpilot.io/blog/troubleshooting-course-labs-planted-faults)
- [NetPilot for training providers](https://www.netpilot.io/for-training-providers)
- [Network Engineer Interview Lab: 3 OSPF and BGP Faults on Real Cisco IOS](network-engineer-interview-lab.md)
- [Cisco IOS OSPF MTU Mismatch Lab: Neighbors Stuck in EXSTART](cisco-ios-ospf-mtu-mismatch.md)
- [RFC 2328, OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=I%20build%20course%20labs%20for%20a%20CCNP%20bootcamp.%20Build%20a%20troubleshooting%20lab%20on%20Cisco%20and%20Arista%20routers%3A%20OSPF%20inside%2C%20eBGP%20to%20a%20provider%2C%20two%20hosts.%20Plant%20three%20faults%2C%20easy%20to%20hard%2C%20each%20as%20its%20own%20file%20I%20can%20apply%20to%20the%20clean%20lab.%20Prove%20each%20fault%20on%20the%20routers%3A%20clean%20lab%20healthy%2C%20fault%20applied%20with%20the%20symptom%20a%20student%20sees%2C%20the%20reference%20fix%2C%20healthy%20again.%20Then%20save%20the%20package%3A%20topology%2C%20clean%20configs%2C%20the%20three%20fault%20files%2C%20the%20checks%20and%20the%20answer%20key.)
