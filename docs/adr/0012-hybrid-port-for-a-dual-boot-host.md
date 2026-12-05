# 12. A hybrid port on the CRS310 for a dual-boot host

## Status

Accepted

## Context

This ADR covers one kind of CRS310 port: a hybrid port, untagged in VLAN
`main` and tagged in VLAN `servers`. It is used today for one host only, on
`ether8`. Nothing here changes the RB5009, the trunk or the firewall.

The host on `ether8` is a mini PC ("nucbox") that dual-boots, and the two
systems never run at the same time:

- **Windows 11** — a gaming machine. It knows nothing about VLANs and sends
  every frame untagged.
- **Proxmox** — manages itself on `vmbr0.20`, so its management traffic is
  tagged VLAN 20 (`servers`). Its VMs either carry tag 20 or go out untagged.

Until this change `ether8` was an access port in `servers` (PVID 20), so
whichever system booted landed in `servers`. A single-VLAN access port cannot
serve both systems: one PVID has to cover Windows' untagged traffic, and
Proxmox needs its own tagged VLAN on the same cable.

Nothing else has to change for traffic to flow. The trunk on `ether1` already
carries both VLANs tagged on both ends. Proxmox is reached over WireGuard
through the existing `wg-trusted` -> `SERVERS` accept.

## Decision

`routeros_switch` gets a third kind of port, `routeros_switch_hybrid_ports`:

- PVID = `routeros_vlans.main.id`: untagged frames go to `main`;
- in the VLAN table: `untagged` in the `main` row, `tagged` in the `servers`
  row, next to the trunk.

`ether8` moves from `routeros_switch_servers_vlan_ports` to this list. An assert
at the top of the role makes sure no port sits in two of the main / servers /
hybrid lists or is the trunk port.

**Why PVID `main` and not `servers`.** The PVID decides where everything that
does not tag ends up, and Windows never tags. With PVID `servers`, booting the
gaming PC would put it in the most trusted segment, next to the QNAP and
Vaultwarden. The firewall's `main` -> `servers` default-deny (ADR-0006) would
not apply, because that traffic is switched inside VLAN 20 and never passes
through the router. With PVID `main`, Windows ends up where every other client
already is. Proxmox loses nothing, because it already tags its management
traffic.

**ADR-0010 still holds as it is.** The CRS310 has no address in `main`, so the
bridge still does not appear in the `main` row (case 3). It stays `tagged` in
the `servers` row, because the switch's management address is on
`vlan-servers` (case 2). A hybrid port changes which physical ports are in each
row. It does not change where the switch's CPU attaches, so none of the three
cases changes.

## Alternatives considered

- **A separate cable and a second switch port for Windows** (one access port
  in `main` for Windows, one in `servers` for Proxmox). Rejected:
  - It needs a second NIC on the mini PC and a second switch port, and every
    copper port on the CRS310 is already assigned.
  - It would not isolate anything. Both systems boot on the same hardware, so
    Windows can use the Proxmox NIC and its cable as well. The boundary would
    look stronger on paper than in practice.

## Consequences

- **A Proxmox VM with no VLAN tag set lands in `main`**, not `servers`. A VM
  that belongs in `servers` must have tag 20 on its virtual NIC. If it does
  not, it gets a dynamic lease from the `main` pool, falls under the
  `main` -> `servers` default-deny like any other client, and is reachable
  from every device in `main`. This is a known cost. It is also the safer way
  to fail: a forgotten tag lands a VM in the less trusted segment, never in
  the more trusted one.
- **The port accepts tagged VLAN 20 whatever system is booted.** The switch
  cannot tell Windows from Proxmox. Windows does not tag by default, but
  anything with administrator rights on Windows can set a VLAN ID on the NIC
  driver and reach `servers` at layer 2, past the RB5009 firewall. PVID `main`
  keeps the default case right. It does not protect against a compromised
  Windows. As the rejected alternative shows, a second cable would not close
  this either.
- The `nucbox` reservation in `routeros_servers_vlan_hosts` still serves
  Proxmox: a Linux VLAN sub-interface inherits its parent's MAC, so `vmbr0.20`
  sends the reserved MAC into VLAN 20. Windows, with the same MAC, gets a
  dynamic lease from the `main` DHCP server. The two servers are separate, so
  the shared MAC is not a conflict.
- During the switch run `ether8`'s PVID changes before the VLAN table does, so
  the host on it loses the network for a moment. A Proxmox that still runs its
  management untagged on `vmbr0` loses access after the run until it moves to
  `vmbr0.20`. Schedule the change with Windows booted or Proxmox switched over
  at its console.
- The `tagged` / `untagged` strings are compared with what the API returns, so
  their order matters. The role builds them as main ports + hybrid ports, and
  trunk + hybrid ports + bridge. This is assumed to match the order RouterOS
  returns, as the existing `ether1,bridge` row already does, as long as hybrid
  ports are numbered after the access ports next to them. The first hardware
  run's idempotence gate is what confirms it. If that gate shows a lasting
  change on a `bridge vlan` row that differs only in order, this is the cause.
