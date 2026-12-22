# Terraform Test on Cisco Nexus: A Trunk Change With "0 to Destroy" That Cuts Two VLANs

`terraform plan` says 1 to add, 0 to change, 0 to destroy. The apply takes a second, and every ping across the trunk stops. Run your own Terraform change on Nexus switches in a lab and read the traffic, not only the plan.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=Test%20my%20Terraform%20change%20on%20a%20lab%20before%20I%20run%20it%20in%20production.%0A%0ABuild%20this%20network%3A%20LEAF1%20and%20LEAF2%20are%20Cisco%20Nexus%209000v%20switches%20with%20one%20trunk%20between%20them%20that%20allows%20VLANs%2010%20and%2020%20only.%20Put%20one%20Linux%20host%20in%20VLAN%2010%20%2810.10.10.0%2F24%29%20and%20one%20in%20VLAN%2020%20%2810.10.20.0%2F24%29%20on%20each%20switch.%20Turn%20on%20feature%20nxapi%20on%20LEAF1.%0A%0AThe%20change%3A%20add%20VLAN%2030%20to%20the%20trunk%20on%20LEAF1.%20Terraform%20has%20never%20managed%20this%20switch%2C%20so%20the%20state%20is%20empty.%20This%20is%20my%20resource%2C%20run%20it%20exactly%20as%20written%20with%20the%20CiscoDevNet%2Fnxos%20provider%20and%20only%20fill%20in%20the%20trunk%20port%3A%0A%0Aresource%20%22nxos_physical_interface%22%20%22trunk%22%20%7B%0A%20%20physical_interfaces%20%3D%20%7B%0A%20%20%20%20%22%3Ctrunk%20port%3E%22%20%3D%20%7B%0A%20%20%20%20%20%20layer%20%20%20%20%20%20%20%3D%20%22Layer2%22%0A%20%20%20%20%20%20mode%20%20%20%20%20%20%20%20%3D%20%22trunk%22%0A%20%20%20%20%20%20trunk_vlans%20%3D%20%2230%22%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A%0A1.%20Ping%20between%20the%20two%20VLAN%2010%20hosts%20and%20between%20the%20two%20VLAN%2020%20hosts%2C%20and%20save%20the%20trunk%20state%20on%20LEAF1.%0A2.%20Run%20terraform%20plan%20and%20show%20me%20its%20summary%20line.%0A3.%20Run%20terraform%20apply%2C%20then%20repeat%20the%20pings%20and%20the%20trunk%20check.%0A4.%20If%20anything%20broke%2C%20tell%20me%20what%20the%20plan%20did%20not%20show.%20Put%20LEAF1%20back%20to%20the%20starting%20config%2C%20fix%20the%20resource%2C%20start%20from%20an%20empty%20state%2C%20apply%20it%20and%20repeat%20the%20checks.%0A5.%20Run%20terraform%20plan%20one%20more%20time%20and%20show%20me%20that%20it%20has%20nothing%20to%20change.%0A%0AShow%20me%20one%20table%20with%20every%20check%20before%2C%20after%20my%20change%20and%20after%20the%20fixed%20one.%20Save%20the%20Terraform%20files%2C%20both%20plans%20and%20the%20results%20as%20files%20in%20my%20workspace%2E), or paste it:

> Test my Terraform change on a lab before I run it in production.
>
> Build this network: LEAF1 and LEAF2 are Cisco Nexus 9000v switches with one trunk between them that allows VLANs 10 and 20 only. Put one Linux host in VLAN 10 (10.10.10.0/24) and one in VLAN 20 (10.10.20.0/24) on each switch. Turn on feature nxapi on LEAF1.
>
> The change: add VLAN 30 to the trunk on LEAF1. Terraform has never managed this switch, so the state is empty. This is my resource, run it exactly as written with the CiscoDevNet/nxos provider and only fill in the trunk port:
>
> ```hcl
> resource "nxos_physical_interface" "trunk" {
>   physical_interfaces = {
>     "<trunk port>" = {
>       layer       = "Layer2"
>       mode        = "trunk"
>       trunk_vlans = "30"
>     }
>   }
> }
> ```
>
> 1. Ping between the two VLAN 10 hosts and between the two VLAN 20 hosts, and save the trunk state on LEAF1.
> 2. Run terraform plan and show me its summary line.
> 3. Run terraform apply, then repeat the pings and the trunk check.
> 4. If anything broke, tell me what the plan did not show. Put LEAF1 back to the starting config, fix the resource, start from an empty state, apply it and repeat the checks.
> 5. Run terraform plan one more time and show me that it has nothing to change.
>
> Show me one table with every check before, after my change and after the fixed one. Save the Terraform files, both plans and the results as files in my workspace.

Swap in your own resource and keep the five steps.

## What You'll Build

![LEAF1 and LEAF2 (Cisco Nexus 9000v) joined by one trunk that allows VLANs 10 and 20. H10A (10.10.10.11) and H20A (10.10.20.11) hang off LEAF1, H10B (10.10.10.12) and H20B (10.10.20.12) off LEAF2. Terraform changes LEAF1](images/terraform-nexus-trunk-test.png)

- 2 Cisco Nexus 9000v switches with one trunk that allows VLANs 10 and 20
- 4 Linux hosts, one per VLAN on each switch
- Terraform with the CiscoDevNet/nxos provider, talking to LEAF1 over NX-API
- Pings and the trunk state before the change, after your resource and after the fix

## Concepts Demonstrated

- What a Terraform plan compares: your code and its state, not the switch's existing config when the state is empty
- Why `trunk_vlans` is the whole allowed list and not an addition to it
- An NX-OS checkpoint and rollback as the way back during a test
- A plan with nothing to change as the last check

## What the Recorded Run Showed

Before the change both VLANs answered 5 of 5. The plan read `1 to add, 0 to change, 0 to destroy` and never mentioned the `10,20` already on the port. After the apply the trunk allowed only VLAN 30 and both VLANs answered 0 of 5. After the rollback and the fixed resource (`trunk_vlans = "10,20,30"`), both answered 5 of 5 and the next plan said `No changes`.

## Vendors Used

- Cisco Nexus 9000v, NX-OS (LEAF1, LEAF2)
- Linux hosts (network-multitool)

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Import the trunk into the Terraform state first, then plan the same change and compare the two plans"
- "Add the VLAN 30 resource and a host in VLAN 30 on each switch, then ping between them"
- "Do the same change with cisco.nxos in Ansible and put both results in one table"

## Related Resources

- Run it yourself: [terraform-nexus-trunk](https://github.com/netpilot-labs/network-labs/tree/main/cisco/terraform-nexus-trunk) in network-labs
- [Terraform on Cisco Nexus: test the plan on a lab](https://www.netpilot.io/blog/test-terraform-network-changes?utm_source=github&utm_medium=organic&utm_campaign=2026-12-test-automation-before-production), the full run · [watch it from 2:42](https://www.youtube.com/watch?v=QhnODqxJXPA&t=162s)
- [Network automation lab](https://www.netpilot.io/network-automation-lab?utm_source=github&utm_medium=organic&utm_campaign=2026-12-test-automation-before-production)
- [Ansible Playbook Test: A VLAN Change on Cisco Trunks](ansible-playbook-vlan-trunk-test.md)
- [Cisco Nexus VXLAN EVPN fabric](../data-center/cisco-nexus-vxlan-evpn-fabric.md)
- [NetPilot Cisco Nexus lab](https://www.netpilot.io/cisco-nexus-lab)
- [Terraform Registry: the CiscoDevNet nxos provider](https://registry.terraform.io/providers/CiscoDevNet/nxos/latest/docs)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=Test%20my%20Terraform%20change%20on%20a%20lab%20before%20I%20run%20it%20in%20production.%0A%0ABuild%20this%20network%3A%20LEAF1%20and%20LEAF2%20are%20Cisco%20Nexus%209000v%20switches%20with%20one%20trunk%20between%20them%20that%20allows%20VLANs%2010%20and%2020%20only.%20Put%20one%20Linux%20host%20in%20VLAN%2010%20%2810.10.10.0%2F24%29%20and%20one%20in%20VLAN%2020%20%2810.10.20.0%2F24%29%20on%20each%20switch.%20Turn%20on%20feature%20nxapi%20on%20LEAF1.%0A%0AThe%20change%3A%20add%20VLAN%2030%20to%20the%20trunk%20on%20LEAF1.%20Terraform%20has%20never%20managed%20this%20switch%2C%20so%20the%20state%20is%20empty.%20This%20is%20my%20resource%2C%20run%20it%20exactly%20as%20written%20with%20the%20CiscoDevNet%2Fnxos%20provider%20and%20only%20fill%20in%20the%20trunk%20port%3A%0A%0Aresource%20%22nxos_physical_interface%22%20%22trunk%22%20%7B%0A%20%20physical_interfaces%20%3D%20%7B%0A%20%20%20%20%22%3Ctrunk%20port%3E%22%20%3D%20%7B%0A%20%20%20%20%20%20layer%20%20%20%20%20%20%20%3D%20%22Layer2%22%0A%20%20%20%20%20%20mode%20%20%20%20%20%20%20%20%3D%20%22trunk%22%0A%20%20%20%20%20%20trunk_vlans%20%3D%20%2230%22%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A%0A1.%20Ping%20between%20the%20two%20VLAN%2010%20hosts%20and%20between%20the%20two%20VLAN%2020%20hosts%2C%20and%20save%20the%20trunk%20state%20on%20LEAF1.%0A2.%20Run%20terraform%20plan%20and%20show%20me%20its%20summary%20line.%0A3.%20Run%20terraform%20apply%2C%20then%20repeat%20the%20pings%20and%20the%20trunk%20check.%0A4.%20If%20anything%20broke%2C%20tell%20me%20what%20the%20plan%20did%20not%20show.%20Put%20LEAF1%20back%20to%20the%20starting%20config%2C%20fix%20the%20resource%2C%20start%20from%20an%20empty%20state%2C%20apply%20it%20and%20repeat%20the%20checks.%0A5.%20Run%20terraform%20plan%20one%20more%20time%20and%20show%20me%20that%20it%20has%20nothing%20to%20change.%0A%0AShow%20me%20one%20table%20with%20every%20check%20before%2C%20after%20my%20change%20and%20after%20the%20fixed%20one.%20Save%20the%20Terraform%20files%2C%20both%20plans%20and%20the%20results%20as%20files%20in%20my%20workspace%2E)
