# Ansible Playbook Test: A VLAN Change on Cisco Trunks That Reports Success and Cuts Two VLANs

Paste your playbook, get the network it targets, and see what it does to real traffic. This one adds a VLAN to two Cisco trunks, reports `changed=2 failed=0`, and stops every ping between the access switches.

## The Prompt

Open it [prefilled in NetPilot](https://app.netpilot.io/?prompt=Test%20my%20Ansible%20playbook%20on%20a%20lab%20before%20I%20run%20it%20in%20production.%0A%0ABuild%20this%20network%3A%20CORE%20and%20ACC1%20are%20Cisco%20IOS%20switches%2C%20ACC2%20is%20an%20Arista%20switch.%20CORE%20has%20one%20trunk%20to%20ACC1%20and%20one%20trunk%20to%20ACC2%2C%20and%20both%20trunks%20allow%20VLANs%2010%20and%2020%20only.%20Put%20one%20Linux%20host%20in%20VLAN%2010%20%2810.10.10.0%2F24%29%20and%20one%20in%20VLAN%2020%20%2810.10.20.0%2F24%29%20on%20each%20access%20switch.%20Turn%20on%20SSH%20on%20all%20three%20switches.%0A%0AThe%20change%3A%20add%20VLAN%2030%20to%20both%20trunks%20on%20CORE.%20This%20is%20my%20playbook%2C%20run%20it%20exactly%20as%20written%20with%20Ansible%20over%20SSH%3A%0A%0A-%20name%3A%20Add%20VLAN%2030%20to%20the%20access%20trunks%0A%20%20hosts%3A%20core%0A%20%20gather_facts%3A%20false%0A%20%20tasks%3A%0A%20%20%20%20-%20name%3A%20Create%20VLAN%2030%0A%20%20%20%20%20%20cisco.ios.ios_config%3A%0A%20%20%20%20%20%20%20%20parents%3A%20vlan%2030%0A%20%20%20%20%20%20%20%20lines%3A%20name%20CAMERAS%0A%20%20%20%20-%20name%3A%20Allow%20VLAN%2030%20on%20the%20trunks%0A%20%20%20%20%20%20cisco.ios.ios_config%3A%0A%20%20%20%20%20%20%20%20parents%3A%20%22interface%20%7B%7B%20item%20%7D%7D%22%0A%20%20%20%20%20%20%20%20lines%3A%20switchport%20trunk%20allowed%20vlan%2030%0A%20%20%20%20%20%20loop%3A%20%22%7B%7B%20trunks%20%7D%7D%22%0A%0A1.%20Ping%20between%20the%20two%20VLAN%2010%20hosts%20and%20between%20the%20two%20VLAN%2020%20hosts%2C%20and%20save%20the%20trunk%20state%20on%20CORE.%0A2.%20Run%20the%20playbook%20with%20--check%20--diff%20and%20show%20me%20what%20it%20says.%0A3.%20Run%20it%20for%20real%2C%20then%20repeat%20the%20pings%20and%20the%20trunk%20check.%0A4.%20If%20anything%20broke%2C%20tell%20me%20which%20line%20did%20it.%20Put%20the%20switches%20back%20to%20the%20starting%20config%2C%20fix%20the%20playbook%2C%20run%20it%20again%20and%20repeat%20the%20checks.%0A5.%20Run%20the%20fixed%20playbook%20one%20more%20time%20and%20show%20me%20that%20it%20changes%20nothing.%0A%0AShow%20me%20one%20table%20with%20every%20check%20before%2C%20after%20my%20playbook%20and%20after%20the%20fixed%20one.%20Save%20the%20inventory%2C%20both%20playbooks%20and%20the%20results%20as%20files%20in%20my%20workspace%2E), or paste it:

> Test my Ansible playbook on a lab before I run it in production.
>
> Build this network: CORE and ACC1 are Cisco IOS switches, ACC2 is an Arista switch. CORE has one trunk to ACC1 and one trunk to ACC2, and both trunks allow VLANs 10 and 20 only. Put one Linux host in VLAN 10 (10.10.10.0/24) and one in VLAN 20 (10.10.20.0/24) on each access switch. Turn on SSH on all three switches.
>
> The change: add VLAN 30 to both trunks on CORE. This is my playbook, run it exactly as written with Ansible over SSH:
>
> ```yaml
> - name: Add VLAN 30 to the access trunks
>   hosts: core
>   gather_facts: false
>   tasks:
>     - name: Create VLAN 30
>       cisco.ios.ios_config:
>         parents: vlan 30
>         lines: name CAMERAS
>     - name: Allow VLAN 30 on the trunks
>       cisco.ios.ios_config:
>         parents: "interface {{ item }}"
>         lines: switchport trunk allowed vlan 30
>       loop: "{{ trunks }}"
> ```
>
> 1. Ping between the two VLAN 10 hosts and between the two VLAN 20 hosts, and save the trunk state on CORE.
> 2. Run the playbook with --check --diff and show me what it says.
> 3. Run it for real, then repeat the pings and the trunk check.
> 4. If anything broke, tell me which line did it. Put the switches back to the starting config, fix the playbook, run it again and repeat the checks.
> 5. Run the fixed playbook one more time and show me that it changes nothing.
>
> Show me one table with every check before, after my playbook and after the fixed one. Save the inventory, both playbooks and the results as files in my workspace.

Swap in your own playbook, vendors and VLANs. Keep the five steps.

## What You'll Build

![CORE (Cisco IOS) has one trunk to ACC1 (Cisco IOS) and one trunk to ACC2 (Arista EOS), both allowing VLANs 10 and 20. PC10A and PC20A hang off ACC1, PC10B and PC20B off ACC2, one host per VLAN on each access switch](images/ansible-playbook-vlan-trunk-test.png)

- 2 Cisco IOL-L2 switches and 1 Arista cEOS switch, joined by two trunks that allow VLANs 10 and 20
- 4 Linux hosts, one per VLAN on each access switch
- Ansible over SSH to CORE, with the inventory and playbooks saved as files
- Pings and the trunk state before the change, after your playbook, after the fix and after a second run

## Concepts Demonstrated

- Why a green Ansible recap says the line was sent, not that the network still works
- `switchport trunk allowed vlan 30` replaces the list on Cisco IOS, `add 30` extends it
- What `--check --diff` shows for `ios_config`, and what it leaves out
- A resource module (`ios_l2_interfaces`, `state: merged`) beside raw config lines
- Idempotence as a test: the fixed playbook's second run reports `changed=0`

## What the Recorded Run Showed

Before the change, 20 of 20 pings answered. The dry run printed `changed` and no diff. The real run ended `ok=2 changed=2 failed=0`, both trunks allowed only VLAN 30, and 0 of 20 pings answered. After the rollback and the fixed playbook, 20 of 20 answered with `10,20,30` on both trunks, and a second run changed nothing. The first rollback failed too: Ansible split `lines: switchport trunk allowed vlan 10,20` at the comma, and writing it as a YAML list fixed it.

## Vendors Used

- Cisco IOL-L2 (CORE, ACC1)
- Arista cEOS (ACC2)
- Linux hosts (network-multitool)

## Difficulty

⭐⭐ Intermediate

## Variations to Try

- "Add VLAN 30 to ACC1 and ACC2 as well, put a camera host on each and ping between them"
- "Write the same change for an Arista core with arista.eos and run the same checks"
- "Add a task that fails the playbook when a VLAN disappears from a trunk"
- "Here is my own playbook and inventory. Build the switches it targets and run the same five steps"

## Related Resources

- Run it yourself: [ansible-vlan-trunk-cisco-arista](https://github.com/netpilot-labs/network-labs/tree/main/multi-vendor/ansible-vlan-trunk-cisco-arista) in network-labs
- [Test Ansible playbooks on Cisco before production](https://www.netpilot.io/blog/test-ansible-playbook-before-production?utm_source=github&utm_medium=organic&utm_campaign=2026-12-test-automation-before-production), the full run · [watch it](https://www.youtube.com/watch?v=QhnODqxJXPA)
- [Network automation lab](https://www.netpilot.io/network-automation-lab?utm_source=github&utm_medium=organic&utm_campaign=2026-12-test-automation-before-production)
- [Terraform Test on Cisco Nexus](terraform-nexus-trunk-test.md)
- [Change Validation Workflow](change-validation-workflow.md)
- [BGP Policy Change Validation](bgp-policy-change.md)
- [NetPilot network change validation](https://www.netpilot.io/network-change-validation)
- [Ansible: the cisco.ios.ios_l2_interfaces module](https://docs.ansible.com/ansible/latest/collections/cisco/ios/ios_l2_interfaces_module.html)
- [Ansible: check mode and diff mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html)

## Try It

[**Open in NetPilot →**](https://app.netpilot.io/?prompt=Test%20my%20Ansible%20playbook%20on%20a%20lab%20before%20I%20run%20it%20in%20production.%0A%0ABuild%20this%20network%3A%20CORE%20and%20ACC1%20are%20Cisco%20IOS%20switches%2C%20ACC2%20is%20an%20Arista%20switch.%20CORE%20has%20one%20trunk%20to%20ACC1%20and%20one%20trunk%20to%20ACC2%2C%20and%20both%20trunks%20allow%20VLANs%2010%20and%2020%20only.%20Put%20one%20Linux%20host%20in%20VLAN%2010%20%2810.10.10.0%2F24%29%20and%20one%20in%20VLAN%2020%20%2810.10.20.0%2F24%29%20on%20each%20access%20switch.%20Turn%20on%20SSH%20on%20all%20three%20switches.%0A%0AThe%20change%3A%20add%20VLAN%2030%20to%20both%20trunks%20on%20CORE.%20This%20is%20my%20playbook%2C%20run%20it%20exactly%20as%20written%20with%20Ansible%20over%20SSH%3A%0A%0A-%20name%3A%20Add%20VLAN%2030%20to%20the%20access%20trunks%0A%20%20hosts%3A%20core%0A%20%20gather_facts%3A%20false%0A%20%20tasks%3A%0A%20%20%20%20-%20name%3A%20Create%20VLAN%2030%0A%20%20%20%20%20%20cisco.ios.ios_config%3A%0A%20%20%20%20%20%20%20%20parents%3A%20vlan%2030%0A%20%20%20%20%20%20%20%20lines%3A%20name%20CAMERAS%0A%20%20%20%20-%20name%3A%20Allow%20VLAN%2030%20on%20the%20trunks%0A%20%20%20%20%20%20cisco.ios.ios_config%3A%0A%20%20%20%20%20%20%20%20parents%3A%20%22interface%20%7B%7B%20item%20%7D%7D%22%0A%20%20%20%20%20%20%20%20lines%3A%20switchport%20trunk%20allowed%20vlan%2030%0A%20%20%20%20%20%20loop%3A%20%22%7B%7B%20trunks%20%7D%7D%22%0A%0A1.%20Ping%20between%20the%20two%20VLAN%2010%20hosts%20and%20between%20the%20two%20VLAN%2020%20hosts%2C%20and%20save%20the%20trunk%20state%20on%20CORE.%0A2.%20Run%20the%20playbook%20with%20--check%20--diff%20and%20show%20me%20what%20it%20says.%0A3.%20Run%20it%20for%20real%2C%20then%20repeat%20the%20pings%20and%20the%20trunk%20check.%0A4.%20If%20anything%20broke%2C%20tell%20me%20which%20line%20did%20it.%20Put%20the%20switches%20back%20to%20the%20starting%20config%2C%20fix%20the%20playbook%2C%20run%20it%20again%20and%20repeat%20the%20checks.%0A5.%20Run%20the%20fixed%20playbook%20one%20more%20time%20and%20show%20me%20that%20it%20changes%20nothing.%0A%0AShow%20me%20one%20table%20with%20every%20check%20before%2C%20after%20my%20playbook%20and%20after%20the%20fixed%20one.%20Save%20the%20inventory%2C%20both%20playbooks%20and%20the%20results%20as%20files%20in%20my%20workspace%2E)
