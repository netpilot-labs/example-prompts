<p align="center">
  <a href="https://www.netpilot.io">
    <img src="https://www.netpilot.io/netpilot-logo.svg" alt="NetPilot" width="280" />
  </a>
</p>

<p align="center">
  <strong>Copy-paste prompts for NetPilot.</strong> Describe any network in plain English and deploy a working multi-vendor lab in minutes.
</p>

<p align="center">
  <a href="https://app.netpilot.io">Open NetPilot</a> &middot;
  <a href="https://www.netpilot.io">Website</a> &middot;
  <a href="https://www.netpilot.io/docs">Docs</a> &middot;
  <a href="https://www.netpilot.io/blog">Blog</a> &middot;
  <a href="https://www.linkedin.com/company/netpilot">LinkedIn</a> &middot;
  <a href="https://x.com/netpilotio">X</a>
</p>

---

## What is this?

A curated library of natural-language prompts you can copy and paste directly into [NetPilot](https://app.netpilot.io). Each prompt builds a fully working multi-vendor network lab with real device CLIs on isolated cloud infrastructure, ready in minutes. The tested lab files behind them are in [network-labs](https://github.com/netpilot-labs/network-labs).

The tested lab files (topology and configs) for many of these prompts are in [network-labs](https://github.com/netpilot-labs/network-labs), ready to deploy with containerlab on your own Linux host.

**Vendors supported:** Cisco IOL · Juniper cRPD and vJunos · Arista cEOS · Nokia SR Linux · Palo Alto PAN-OS · Fortinet FortiGate · SONiC · FRR · MikroTik RouterOS

## Find a prompt by task

The jobs engineers ask about, each with a prompt that does it on real network operating systems:

- **Rehearse a network migration before the cutover:** [Cisco to Arista](change-validation/vendor-migration-cisco-to-arista.md) · [a Cisco Catalyst core to Nexus, and back](change-validation/catalyst-to-nexus-core-cutover-rollback.md) · [any vendor swap, with a go or no-go](change-validation/vendor-migration-rehearsal.md) · [Cisco to Aruba AOS-CX](change-validation/cisco-to-aruba-aos-cx-migration.md) · [a router swap](change-validation/router-swap-flood-rehearsal.md)
- **Test network automation before production:** [an Ansible playbook on Cisco trunks](change-validation/ansible-playbook-vlan-trunk-test.md) · [a Terraform change on Cisco Nexus](change-validation/terraform-nexus-trunk-test.md)
- **Test a network change before production:** [the change validation workflow](change-validation/change-validation-workflow.md) · [a BGP policy change](change-validation/bgp-policy-change.md) · [a Cisco BGP change on a team lab](change-validation/validate-a-change-on-the-team-lab.md) · [a Juniper edge change beside an Arista fabric](multi-vendor/juniper-provider-change-rehearsal.md) · [an IOS XR core change with a Nexus edge, from the running configs](multi-vendor/ios-xr-nexus-change-rehearsal.md) · [a health check that missed an outage like Azure's](change-validation/azure-outage-health-check.md) · [DNS timeouts like the Azure outage's, at a Cisco branch](change-validation/azure-outage-dns-timeouts.md) · [an FRR ROV policy in an RPKI outage](change-validation/rpki-outage-rov-policy.md) · [leaving an AS, as in the RETN ban](change-validation/retn-ban-leave-an-as.md)
- **Validate a network design before you build or buy:** [an EVPN-VXLAN fabric](multi-vendor/evpn-vxlan-fabric-design-check.md) · [dual-ISP BGP failover](multi-vendor/dual-isp-bgp-edge-failover-test.md) · [an SRv6 core](multi-vendor/srv6-core-design-check.md) · [a SONiC fabric with a spine down](poc/design-validation-spine-failure.md)
- **Reproduce and fix a network fault:** [OSPF stuck in EXSTART](troubleshooting/cisco-ios-ospf-mtu-mismatch.md) · [three planted OSPF and BGP faults](troubleshooting/network-engineer-interview-lab.md) · [a troubleshooting course lab](troubleshooting/course-lab-planted-faults-cisco-arista.md) · [a BGP fault from your configs](troubleshooting/reproduce-fault-from-configs.md) · [IPv6 down, IPv4 up](troubleshooting/ipv6-fails-ipv4-works-acl-neighbor-discovery.md) · [ping works, the name does not](troubleshooting/dns-fails-ping-works-wrong-resolver.md)
- **Build a customer demo or proof of concept lab:** [a lab matched to the customer's network](poc/customer-matched-demo-lab.md) · [the prospect's Cisco network with your Arista switch in it](multi-vendor/poc-prospect-cisco-network-arista.md)
- **Practise a vendor CLI or a certification:** [Juniper vJunos](routing/juniper-vjunos-ospf-two-routers.md) · [MikroTik RouterOS](routing/mikrotik-routeros-practice-lab.md) · [multi-area OSPF on Cisco](routing/ospf-multi-area-with-abr.md)
- **A GNS3 or EVE-NG alternative in the cloud:** every prompt here builds its lab in the browser, with no emulator to install and no lab server to run. Start with [Cisco, Arista and Junos in OSPF area 0](multi-vendor/all-vendors-ospf-area-0.md#from-chatgpt).

## How to use

1. Browse the categories below
2. Open a prompt file
3. Copy the prompt block
4. Paste it into [app.netpilot.io](https://app.netpilot.io)
5. Watch your lab deploy

## Categories

### 🚦 Routing
Foundational and advanced routing protocol labs.

- [MikroTik CHR OSPF Lab: Two RouterOS Routers](routing/mikrotik-chr-ospf-two-routers.md) ⭐
- [MikroTik RouterOS Practice Lab](routing/mikrotik-routeros-practice-lab.md) ⭐
- [Arista cEOS eBGP Lab: Two Switches and Two Hosts](routing/arista-ceos-ebgp-two-switches.md) ⭐
- [SONiC eBGP Lab: Two Switches on One Link](routing/sonic-ebgp-two-switches.md) ⭐
- [Juniper vJunos OSPF Lab: Two Routers and Two Hosts](routing/juniper-vjunos-ospf-two-routers.md) ⭐
- [OSPF Single Area: Three Router Lab](routing/ospf-single-area-three-routers.md) ⭐ · the same lab from a ChatGPT chat: [announcement](https://github.com/orgs/netpilot-labs/discussions/13)
- [MikroTik Dual WAN Failover with PCC](routing/mikrotik-dual-wan-pcc-failover.md) ⭐⭐
- [OSPF Multi-Area with ABR](routing/ospf-multi-area-with-abr.md) ⭐⭐ · the same lab from a Claude chat: [announcement](https://github.com/orgs/netpilot-labs/discussions/10)
- [OSPF ↔ BGP Redistribution](routing/ospf-bgp-redistribution.md) ⭐⭐
- [Open Source Routing Lab: FRRouting BGP + OSPF](routing/frr-open-source-routing-lab.md) ⭐⭐
- [eBGP Three-AS Multi-Vendor](routing/bgp-ebgp-three-as.md) ⭐⭐
- [IPv6 Dual-Stack Network](routing/ipv6-dual-stack.md) ⭐⭐
- [BGP Route Reflector Cluster](routing/bgp-route-reflector-cluster.md) ⭐⭐⭐
- [BGP Confederation](routing/bgp-confederation.md) ⭐⭐⭐
- [IS-IS Level 1/2 Hierarchical Backbone](routing/isis-level-1-2-backbone.md) ⭐⭐⭐
- [DMVPN Hub-and-Spoke](routing/dmvpn-hub-and-spoke.md) ⭐⭐⭐
- [FRR Babel Mesh Network](routing/frr-babel-mesh.md) ⭐⭐⭐

### 🏢 Data Center
Modern leaf-spine, EVPN-VXLAN, and AI workload fabrics.

- [Clos Fabric with BGP Underlay (L3-Only)](data-center/clos-fabric-bgp-underlay.md) ⭐⭐
- [Cisco Nexus VXLAN EVPN Fabric on Nexus 9000v](data-center/cisco-nexus-vxlan-evpn-fabric.md) ⭐⭐
- [Juniper EVPN-VXLAN Spine-Leaf on vJunos](data-center/juniper-evpn-vxlan-vjunos.md) ⭐⭐
- [Arista MLAG Pair with VARP: Dual-Homed Host and Failover](data-center/arista-mlag-varp-pair.md) ⭐⭐
- [SONiC Leaf-Spine with eBGP and ECMP](data-center/sonic-bgp-leaf-spine-ecmp.md) ⭐⭐
- [SONiC EVPN-VXLAN with an L2 VNI](data-center/sonic-evpn-vxlan-l2vni.md) ⭐⭐
- [Leaf-Spine EVPN-VXLAN with Symmetric IRB](data-center/leaf-spine-evpn-vxlan-symmetric-irb.md) ⭐⭐⭐
- [Leaf-Spine EVPN-VXLAN with Asymmetric IRB](data-center/leaf-spine-evpn-vxlan-asymmetric-irb.md) ⭐⭐⭐
- [EVPN-VXLAN Multi-Site DCI](data-center/evpn-vxlan-multi-site-dci.md) ⭐⭐⭐
- [Multi-Tenant VRFs with EVPN](data-center/multi-tenant-vrfs-evpn.md) ⭐⭐⭐
- [GPU Cloud Site Network on Arista and SONiC: Test the Design Before You Cable It](data-center/ai-cloud-site-arista-sonic.md) ⭐⭐⭐
- [AI Cluster RoCEv2 Fabric](data-center/ai-cluster-rocev2-fabric.md) ⭐⭐⭐

### 🌐 Service Provider
MPLS L3VPN, Segment Routing, traffic engineering.

- [MPLS L3VPN Basic](service-provider/mpls-l3vpn-basic.md) ⭐⭐
- [Segment Routing MPLS](service-provider/segment-routing-mpls.md) ⭐⭐⭐
- [SRv6 with uSID on FRR](service-provider/srv6-segment-routing-v6.md) ⭐⭐⭐
- [MPLS Traffic Engineering (SR-TE)](service-provider/mpls-traffic-engineering.md) ⭐⭐⭐
- [Inter-AS L3VPN Option B](service-provider/inter-as-vpn-option-b.md) ⭐⭐⭐
- [FRR SRv6 L3VPN Lab](service-provider/frr-srv6-mpls.md) ⭐⭐⭐

### 🔒 Security
Firewall zones, microsegmentation, zero-trust patterns.

- [Firewall DMZ Zones (Palo Alto)](security/firewall-dmz-zones-palo-alto.md) ⭐⭐
- [Firewall DMZ Zones (Fortinet)](security/firewall-dmz-zones-fortinet.md) ⭐⭐
- [FortiGate Zones, Policy and Source NAT](security/fortigate-zones-policy-nat.md) ⭐⭐
- [IPsec VPN: Site-to-Site](security/ipsec-vpn-site-to-site.md) ⭐⭐
- [Zero-Trust Microsegmentation](security/zero-trust-microsegmentation.md) ⭐⭐⭐
- [DDoS Blackhole (RTBH)](security/ddos-rtbh-blackhole.md) ⭐⭐⭐
- [MikroTik Firewall Hardening After MikroTrick](security/mikrotik-firewall-hardening-mikrotrick.md) ⭐⭐

### 🔀 Multi-Vendor Interop
Where vendors must talk to each other.

- [POC Lab: a Prospect's Cisco Network With Your Arista Switch in It](multi-vendor/poc-prospect-cisco-network-arista.md) ⭐⭐
- [Cisco + Arista EVPN-VXLAN Interop](multi-vendor/cisco-arista-evpn-vxlan-interop.md) ⭐⭐⭐
- [Cisco + Juniper MPLS L3VPN Interop](multi-vendor/cisco-juniper-mpls-l3vpn.md) ⭐⭐⭐
- [SRv6 Core Design Check: Cisco XRd and Juniper vJunos PEs over a Nokia Core](multi-vendor/srv6-core-design-check.md) ⭐⭐⭐
- [EVPN-VXLAN Fabric Design Check: Arista and Nokia Leaves, a Cisco WAN Edge](multi-vendor/evpn-vxlan-fabric-design-check.md) ⭐⭐⭐
- [Dual-ISP BGP Edge Failover Test: a Cisco and a Juniper Edge](multi-vendor/dual-isp-bgp-edge-failover-test.md) ⭐⭐⭐
- [IOS XR and Nexus Change Rehearsal: Paste the Running Configs](multi-vendor/ios-xr-nexus-change-rehearsal.md) ⭐⭐⭐
- [Juniper Provider Change Rehearsal: a Junos Edge and an Arista Fabric](multi-vendor/juniper-provider-change-rehearsal.md) ⭐⭐⭐
- [Juniper + Nokia IS-IS Interop](multi-vendor/juniper-nokia-isis.md) ⭐⭐⭐
- [All-Vendors OSPF Area 0](multi-vendor/all-vendors-ospf-area-0.md) ⭐⭐⭐ · [from ChatGPT, three vendors](multi-vendor/all-vendors-ospf-area-0.md#from-chatgpt)

### ✅ Change Validation
Test changes safely before pushing to production. Start with the **workflow prompt**. It is the overarching pattern (mirror → snapshot → apply → diff) that every specific change type below applies.

- [**Change Validation Workflow** (mirror, snapshot, apply, diff)](change-validation/change-validation-workflow.md) ⭐⭐⭐
- [Firewall Rule Deployment Test](change-validation/firewall-rule-deployment.md) ⭐⭐
- [Firmware Upgrade Failover Test](change-validation/firmware-upgrade-failover.md) ⭐⭐
- [Validate a Cisco BGP Change on Your Team's Shared Lab Before the Window](change-validation/validate-a-change-on-the-team-lab.md) ⭐⭐
- [Ansible Playbook Test: A VLAN Change on Cisco Trunks](change-validation/ansible-playbook-vlan-trunk-test.md) ⭐⭐
- [Terraform Test on Cisco Nexus: A Trunk Change With "0 to Destroy"](change-validation/terraform-nexus-trunk-test.md) ⭐⭐
- [Cisco Catalyst to Nexus Core Migration: The Cutover and the Rollback, Timed](change-validation/catalyst-to-nexus-core-cutover-rollback.md) ⭐⭐⭐
- [Azure Outage: Test the Cisco IP SLA Check That Never Fails Over](change-validation/azure-outage-health-check.md) ⭐⭐
- [Azure Outage DNS Timeouts: Test a Cisco Branch Router With One Flaky Resolver](change-validation/azure-outage-dns-timeouts.md) ⭐⭐
- [RPKI Outage: Test Your FRR ROV Policy When Invalid BGP Routes Come Back](change-validation/rpki-outage-rov-policy.md) ⭐⭐
- [RETN Ban: Prove an AS Is Out of Your BGP Paths on a Cisco Edge](change-validation/retn-ban-leave-an-as.md) ⭐⭐
- [BGP Policy Change Validation](change-validation/bgp-policy-change.md) ⭐⭐⭐
- [OSPF Area Redesign Migration](change-validation/ospf-area-redesign.md) ⭐⭐⭐
- [Data Center VLAN Migration](change-validation/data-center-vlan-migration.md) ⭐⭐⭐
- [OTV-to-EVPN DCI Migration](change-validation/otv-to-evpn-migration.md) ⭐⭐⭐
- [Cisco to Arista Migration: Prove the Swap Before the Order](change-validation/vendor-migration-cisco-to-arista.md) ⭐⭐⭐
- [Vendor Migration Rehearsal: Translate, Diff-Validate, Failover-Test, Go/No-Go](change-validation/vendor-migration-rehearsal.md) ⭐⭐⭐
- [Cisco to Aruba AOS-CX Migration: VSX Core Rehearsal (BYOI)](change-validation/cisco-to-aruba-aos-cx-migration.md) ⭐⭐⭐
- [Router Swap Flood Rehearsal: a New Juniper Router Floods a Legacy Cisco OSPF Core](change-validation/router-swap-flood-rehearsal.md) ⭐⭐⭐
- [NRFU Acceptance Test Plan: Generated, Executed, Signed Off](change-validation/nrfu-acceptance-test-plan.md) ⭐⭐⭐
- [NetBox Site → Digital Twin: Rehearse a Change from Your Source of Truth](change-validation/netbox-site-twin-rehearsal.md) ⭐⭐⭐
- [Source-of-Truth Drift Detection: Nautobot vs Live State (NetBox variant inside)](change-validation/sot-drift-detection.md) ⭐⭐⭐

### 🩺 Troubleshooting
Find a fault from the symptom, fix it and prove it on the CLI.

- [Cisco IOS OSPF MTU Mismatch Lab: Neighbors Stuck in EXSTART](troubleshooting/cisco-ios-ospf-mtu-mismatch.md) ⭐
- [Ping Works, the Name Does Not: a DNS Resolver Fault on Linux in Three Commands](troubleshooting/dns-fails-ping-works-wrong-resolver.md) ⭐
- [Cisco IOS Hub and Spoke OSPF: Design, Deploy, Troubleshoot and Document with an AI Agent](troubleshooting/ai-five-jobs-cisco-ios.md) ⭐⭐
- [Network Engineer Interview Lab: 3 OSPF and BGP Faults on Real Cisco IOS](troubleshooting/network-engineer-interview-lab.md) ⭐⭐
- [Reproduce a BGP Fault From Your Configs on Cisco IOS and Arista EOS, Then Prove the Fix](troubleshooting/reproduce-fault-from-configs.md) ⭐⭐
- [IPv4 Works, IPv6 Does Not: a Dual-Stack Filter Fault on Nokia SR Linux and FRR](troubleshooting/ipv6-fails-ipv4-works-acl-neighbor-discovery.md) ⭐⭐
- [Troubleshooting Course Lab on Cisco and Arista: 3 Planted Faults, Each Proved](troubleshooting/course-lab-planted-faults-cisco-arista.md) ⭐⭐⭐

### 🎯 POC / Sales Engineering
Customer-matched POC labs for sales engineers, solutions architects, and pre-sales teams. Describe the prospect's network in plain English and send them a shareable URL.

- [**Customer-Matched POC Demo Lab** (mirror the prospect's network)](poc/customer-matched-demo-lab.md) ⭐⭐
- [**SONiC Fabric Design Validation** (prove it survives a spine failure)](poc/design-validation-spine-failure.md) ⭐⭐

### 🔬 Research
Cross-vendor bug reproduction, protocol research, scale testing, RFC conformance, for carrier, vendor, hyperscaler, defense, and academic research teams. Companion to the [Network Research Lab](https://www.netpilot.io/network-research-lab) hub.

- [FRR EVPN/VXLAN Leaf-Spine Fabric](research/frr-evpn-vxlan-lab.md) ⭐⭐⭐
- [Cross-Vendor EVPN Bug Reproduction](research/cross-vendor-evpn-bug-reproduction.md) ⭐⭐⭐
- [Outage Forensics Playbook](research/outage-forensics-playbook.md) ⭐⭐⭐
- [Multi-Vendor SONiC Integration Lab](research/multi-vendor-sonic-integration.md) ⭐⭐⭐
- [Mesh Network Research Experiments](research/mesh-network-experiments.md) ⭐⭐⭐
- [BGP Protocol Fuzzing with Scapy](research/bgp-fuzzing-scapy.md) ⭐⭐⭐
- [BGP Convergence Research Experiment](research/bgp-convergence-experiment.md) ⭐⭐⭐
- [Scale Testing 100-Node CLOS Fabric](research/scale-testing-100-node-fabric.md) ⭐⭐⭐
- [Multi-Vendor RFC Conformance Lab](research/rfc-conformance-multi-vendor.md) ⭐⭐⭐

### 🛠️ Advanced
Automation, integration, and complex scenarios.

- [Source-of-Truth Queries: What to Ask an AI Connected to NetBox/Nautobot](advanced/netbox-nautobot-agent-queries.md) ⭐ *(records only, with no lab deployed by default. Labs come from the follow-up prompts.)*
- [Bring Your Own Agent: Drive NetPilot from Claude, Grok Build or Your In-House Agent over MCP](advanced/bring-your-own-agent-mcp.md) ⭐⭐
- [Traffic Generation & Impairment Testing: iperf3 Over a Degraded WAN](advanced/traffic-generation-impairment-testing.md) ⭐⭐
- [QoS End-to-End Marking and Queuing](advanced/qos-end-to-end-marking.md) ⭐⭐⭐
- [Multicast PIM Sparse Mode](advanced/multicast-pim-sparse-mode.md) ⭐⭐⭐
- [Network Telemetry with gNMI Streaming](advanced/network-telemetry-gnmi.md) ⭐⭐⭐
- [NETCONF, gNMI & OpenConfig: Programmable Multi-Vendor](advanced/netconf-gnmi-openconfig.md) ⭐⭐⭐
- [Network-as-Code with Ansible](advanced/network-as-code-with-ansible.md) ⭐⭐⭐

## Difficulty Levels

- ⭐ **Beginner**: single protocol, 2-3 devices, foundational concepts
- ⭐⭐ **Intermediate**: multi-feature, 4-6 devices, real-world patterns
- ⭐⭐⭐ **Advanced**: complex topologies, multi-vendor interop, production-grade scenarios

## Contributing

We welcome community-contributed prompts. See [CONTRIBUTING.md](CONTRIBUTING.md) for the template and submission guide.

Have a prompt that worked great? [Open a PR](https://github.com/netpilot-labs/example-prompts/compare) or [suggest one in an issue](https://github.com/netpilot-labs/example-prompts/issues/new).

## Related Resources

| | |
|---|---|
| **NetPilot platform** | [app.netpilot.io](https://app.netpilot.io) |
| **Documentation** | [www.netpilot.io/docs](https://www.netpilot.io/docs) |
| **Blog tutorials** | [www.netpilot.io/blog](https://www.netpilot.io/blog) |
| **Network Research Lab** | [www.netpilot.io/network-research-lab](https://www.netpilot.io/network-research-lab) |
| **Tested lab files** | [github.com/netpilot-labs/network-labs](https://github.com/netpilot-labs/network-labs) |
| **CCNA Packet Tracer labs** | [github.com/netpilot-labs/ccna-packet-tracer-labs](https://github.com/netpilot-labs/ccna-packet-tracer-labs): free CCNA 200-301 labs as .pkt files, each checked in Packet Tracer 9.0.1, with the prompt that built it |
| **Community discussions** | [github.com/netpilot-labs/community](https://github.com/netpilot-labs/community) |
| **LinkedIn** | [Follow NetPilot](https://www.linkedin.com/company/netpilot): new prompts, lab breakdowns, product updates |
| **Status** | [status.netpilot.io](https://status.netpilot.io) |

## License

MIT. Copy, fork and remix anything in this repo.
