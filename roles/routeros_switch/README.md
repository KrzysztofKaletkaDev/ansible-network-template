# routeros_switch

The CRS310's VLAN / switching configuration. Runs only where
`routeros_device_class == 'switch'` (see `site.yml`). `routeros_common` runs on
this host as well and covers identity, time, the account and service hardening.

- a bridge (`routeros_switch_bridge`) with a VLAN table that **mirrors** the
  RB5009's: `main` (id 1) untagged on `routeros_switch_main_vlan_ports`, `servers`
  (id 20) untagged on `routeros_switch_servers_vlan_ports`, both tagged on the
  trunk; the bridge itself tagged on `servers` (it carries the mgmt address)
- per-port access PVIDs from the two `*_vlan_ports` lists
- hybrid ports (`routeros_switch_hybrid_ports`): untagged `main` with
  PVID = `routeros_vlans.main.id`, plus tagged `servers` — for a host that sends
  both, such as a dual-boot box whose hypervisor manages itself on a tagged VLAN
  20 sub-interface ([ADR-0012](../../docs/adr/0012-hybrid-port-for-a-dual-boot-host.md))
- a start-of-role assert: each port is in at most one of the main / servers /
  hybrid lists and none of them is the trunk port — checked before the dead
  man's switch is armed, so a bad layout touches nothing on the device
- the tagged trunk port (`routeros_switch_trunk_port`) back to the RB5009 —
  added on its own, never through the access-port loops
- the switch's management address (`routeros_switch_mgmt_address`) on the
  `servers` VLAN, plus a default route via `routeros_vlans.servers.gateway`
- exactly one `ansible:default-route`-tagged default route — `ip route` has no
  primary key, so a changed gateway is added rather than updated; a dedicated
  cleanup task removes the stale one after the new one is in place (ADR-0009)
- `vlan-filtering` enabled **after** the table is in place

## First run: cable straight to a laptop, not the trunk

VLAN 1 is tagged on the trunk, so a factory switch (which knows no tags) is
unreachable over the trunk. Bootstrap it directly:

1. Connect a laptop to any access port (or use MAC-Winbox).
2. Create the `netadmin` account (`group=full`), set an address on VLAN 20 and a
   default route, remove the factory DHCP client on the bare bridge, enable
   `/ip service api`.
3. Confirm login, then move the switch into place and cable the trunk.
4. From then on Ansible manages it over the trunk.

See `docs/bootstrap/README.md`.

## Port kinds

| Kind | Variable | PVID | VLAN `main` (id 1) | VLAN `servers` (id 20) |
|---|---|---|---|---|
| access, main | `routeros_switch_main_vlan_ports` | 1 | untagged | — |
| access, servers | `routeros_switch_servers_vlan_ports` | 20 | — | untagged |
| hybrid | `routeros_switch_hybrid_ports` | 1 | untagged | tagged |
| trunk | `routeros_switch_trunk_port` | — (not set) | tagged | tagged |
| the bridge (CPU) | `routeros_switch_bridge` | — | absent (ADR-0010 case 3) | tagged |

A hybrid port sends anything untagged to `main`. On a Proxmox host that means
a VM with no VLAN tag set lands in `main`, not `servers` (ADR-0012).

Moving a port from one list to another leaves nothing behind on the VLAN table
(that task uses `handle_absent_entries: remove`); the `bridge port` entry simply
gets the new PVID.

## Lockout notes

The CRS310 has no serial console. `Włącz filtrowanie VLAN` is the step that can
cut management: the switch chip enforces the table the instant it flips on.

- Mechanism A (dead man's switch) is pulled in at the top of the role while
  `routeros_enable_dead_mans_switch` is true. Disarm after a confirmed run:
  `ansible-playbook -i inventory/hosts.yml site.yml --limit switches --tags clear-rollback`.
- On hardware, keep a Safe Mode session open alongside the run (mechanism B).
- The rollout order is forced: `routeros_interfaces` must already be applied on
  the RB5009 (VLAN 20 routed, the firewall rule that lets the control node reach
  the switch) before the CRS310 at `routeros_switch_mgmt_address` is reachable
  for Ansible at all.

## Rehearsing on CHR

Every `routeros_switch_*` variable lives in `group_vars/switches` — the `test`
group does not inherit it. For a CHR rehearsal, mirror all of them into
`group_vars/test/vars.yml` alongside `routeros_device_class: switch`, or the run
fails with `undefined variable`:

- `routeros_switch_bridge`
- `routeros_switch_mgmt_address`
- `routeros_switch_trunk_port`
- `routeros_switch_main_vlan_ports` / `routeros_switch_servers_vlan_ports`
- `routeros_switch_hybrid_ports` (`[]` if the rehearsal has no hybrid port)

Set the port lists and trunk to match the CHR VM's NIC count.

Override nested variables such as `routeros_vlans` as a **whole dict**, not by
key. Ansible's default `hash_behaviour` is `replace`, so
`routeros_vlans.servers.gateway: "10.0.20.254"` in `group_vars/test/vars.yml`
just creates a variable whose literal name contains dots and does nothing — the
role keeps reading the `group_vars/all` value. Copy the full mapping.

```
ansible-playbook -i inventory/hosts.yml site.yml --limit test --check --diff
ansible-playbook -i inventory/hosts.yml site.yml --limit test --diff
ansible-playbook -i inventory/hosts.yml site.yml --limit test --diff   # changed=0
```

CHR shares one RouterOS instance, so it checks the role logic, the VLAN-table
syntax and idempotence — **not** the trunk between two physical devices or the
hardware switch chip's behaviour on tagging. If the CHR VM's management path is
untagged on a port that this role turns into a VLAN access port, enabling
`vlan-filtering` will cut the API session mid-run — give the VM a separate
always-up management NIC, or expect to re-run after reconnecting.
