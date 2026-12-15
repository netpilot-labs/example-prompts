# Cisco Nexus VXLAN EVPN Fabric on Nexus 9000v: OSPF Underlay, iBGP EVPN, Anycast Gateway

Build a Cisco Nexus VXLAN EVPN fabric on real NX-OS with no server of your own, and prove each layer on the NX-OS CLI.

## The Prompt

Copy this into [NetPilot](https://app.netpilot.io/?vendor=cisco), or [open it with the prompt filled in](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Nexus%20VXLAN%20EVPN%20lab%20on%20NX-OS%3A%20one%20spine%20and%20two%20leaves%20on%20Nexus%209000v%2C%20with%20a%20Linux%20host%20on%20each%20leaf.%20Use%20OSPF%20as%20the%20underlay%20between%20the%20loopbacks%2C%20iBGP%20EVPN%20in%20AS%2065000%20with%20the%20spine%20as%20route%20reflector%2C%20and%20map%20VLAN%2010%20to%20VNI%2010010%20on%20both%20leaves%20with%20an%20anycast%20gateway%20at%20192.168.10.1.%20Put%20host1%20at%20192.168.10.11%2F24%20and%20host2%20at%20192.168.10.12%2F24.%20Deploy%20it%2C%20wait%20for%20every%20switch%20to%20boot%2C%20then%20prove%20it%3A%20OSPF%20neighbors%2C%20the%20BGP%20EVPN%20sessions%2C%20the%20NVE%20peers%20on%20each%20leaf%2C%20the%20host%20MACs%20in%20the%20EVPN%20table%2C%20and%20a%20ping%20from%20host1%20to%20host2.):

> Build a Cisco Nexus VXLAN EVPN lab on NX-OS: one spine and two leaves on Nexus 9000v, with a Linux host on each leaf. Use OSPF as the underlay between the loopbacks, iBGP EVPN in AS 65000 with the spine as route reflector, and map VLAN 10 to VNI 10010 on both leaves with an anycast gateway at 192.168.10.1. Put host1 at 192.168.10.11/24 and host2 at 192.168.10.12/24. Deploy it, wait for every switch to boot, then prove it: OSPF neighbors, the BGP EVPN sessions, the NVE peers on each leaf, the host MACs in the EVPN table, and a ping from host1 to host2.

## What You'll Build

![spine1 (Cisco Nexus 9000v, lo0 10.255.0.1) links to leaf1 (Cisco Nexus 9000v, lo0 10.255.0.11) on 10.0.1.0/31 and to leaf2 (Cisco Nexus 9000v, lo0 10.255.0.12) on 10.0.2.0/31. OSPF underlay, iBGP EVPN with spine1 as route reflector. leaf1 and leaf2 map VLAN 10 to VNI 10010 with the anycast gateway 192.168.10.1. host1 (Linux host, 192.168.10.11) on leaf1, host2 (Linux host, 192.168.10.12) on leaf2](images/cisco-nexus-vxlan-evpn-fabric.png)

- Three Cisco Nexus 9000v switches on NX-OS 10.3(10), one spine and two leaves, with a Linux host on each leaf
- OSPF between the loopbacks on point-to-point /31 fabric links at MTU 9216
- iBGP EVPN in AS 65000, the spine as route reflector, ingress replication over BGP
- VLAN 10 on VNI 10010 on both leaves, the anycast gateway 192.168.10.1 on both
- Six checks in one turn: OSPF neighbors, the BGP EVPN sessions, the NVE peers on each leaf, the host MACs as EVPN type-2 routes, the MAC tables, and a ping from host1 to host2

## Concepts Demonstrated

- The order to check a VXLAN EVPN fabric in: the underlay first, then the overlay, then the data plane
- The NX-OS feature set a VTEP needs: `feature nv overlay`, `nv overlay evpn`, `feature vn-segment-vlan-based`, `feature fabric forwarding`
- The NVE interface: `host-reachability protocol bgp`, a VTEP loopback as source, `ingress-replication protocol bgp` per VNI
- `show nve peers` learn type CP: the remote VTEP came from BGP EVPN, not from flooding
- EVPN type-2 routes: in our run each remote host MAC showed up via the other VTEP with label 10010, and host1 pinged host2 10 of 10
- NX-OS drops a startup line it cannot apply without an error, so the agent read the running config back on each switch before the checks

## Vendors Used

- Cisco Nexus 9000v (NX-OS), your own image (BYOI)
- Linux endpoints

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Shut leaf1's Ethernet1/1 while host1 pings host2, and show the NVE peer and the remote MAC route go away"
- "Add VLAN 20 on VNI 10020 with a second host on each leaf, and route between the two VLANs through the anycast gateway"
- "Add a second spine as a second route reflector and show both EVPN sessions on each leaf"
- "Replace leaf2 with an Arista cEOS leaf and check the EVPN routes between the two vendors"

## Related Resources

- [NetPilot Cisco Nexus lab page](https://www.netpilot.io/cisco-nexus-lab)
- [Tutorial: Cisco Nexus VXLAN EVPN lab on real NX-OS](https://www.netpilot.io/blog/cisco-nexus-vxlan-evpn-lab)
- [Video: this prompt run on real NX-OS](https://www.youtube.com/watch?v=PAyavaA6fs0)
- [NetPilot blog: EVPN-VXLAN data center guide](https://www.netpilot.io/blog/evpn-vxlan-data-center-guide)
- [Cisco Nexus 9000 Series NX-OS VXLAN Configuration Guide](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/103x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-103x.html)
- [RFC 8365: A Network Virtualization Overlay Solution Using EVPN](https://datatracker.ietf.org/doc/html/rfc8365)
- [Juniper EVPN-VXLAN Spine-Leaf on vJunos](juniper-evpn-vxlan-vjunos.md)
- [Leaf-Spine EVPN-VXLAN with Symmetric IRB](leaf-spine-evpn-vxlan-symmetric-irb.md)

## Run it yourself

The tested containerlab files for this lab, to deploy on your own Linux host: [network-labs/cisco/nexus-vxlan-evpn-fabric](https://github.com/netpilot-labs/network-labs/tree/main/cisco/nexus-vxlan-evpn-fabric).

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Nexus%20VXLAN%20EVPN%20lab%20on%20NX-OS%3A%20one%20spine%20and%20two%20leaves%20on%20Nexus%209000v%2C%20with%20a%20Linux%20host%20on%20each%20leaf.%20Use%20OSPF%20as%20the%20underlay%20between%20the%20loopbacks%2C%20iBGP%20EVPN%20in%20AS%2065000%20with%20the%20spine%20as%20route%20reflector%2C%20and%20map%20VLAN%2010%20to%20VNI%2010010%20on%20both%20leaves%20with%20an%20anycast%20gateway%20at%20192.168.10.1.%20Put%20host1%20at%20192.168.10.11%2F24%20and%20host2%20at%20192.168.10.12%2F24.%20Deploy%20it%2C%20wait%20for%20every%20switch%20to%20boot%2C%20then%20prove%20it%3A%20OSPF%20neighbors%2C%20the%20BGP%20EVPN%20sessions%2C%20the%20NVE%20peers%20on%20each%20leaf%2C%20the%20host%20MACs%20in%20the%20EVPN%20table%2C%20and%20a%20ping%20from%20host1%20to%20host2.)
