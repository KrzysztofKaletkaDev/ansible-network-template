# 13. Restricted WireGuard guest peers

## Status

Accepted

## Context

This ADR covers one kind of WireGuard peer: a guest that may reach the
game-streaming host (Sunshine) on VLAN `main` and nothing else. It does not
change what the other peers can do.

`wg0` is in the `LAN` interface list, so any peer reaches all of `main`, the
router's own services, alma on 80/443 and the WAN. `wg-trusted` does not
limit that: it only adds access to the `servers` VLAN, so a peer outside it
is kept out of `servers` and nothing more. That was fine while every peer was
the maintainer's own device. A game-streaming client in another household is
not.

## Decision

`routeros_firewall` gets an address list, `wg-guests`, and four rules that
match it.

**Input chain** — one drop, above `in icmp` and `in from LAN`. A guest gets
nothing on the router itself, its DNS resolver included.

**Forward chain** — two accepts and a drop, above every `LAN` accept:

1. TCP 47984, 47989 and 48010 to `routeros_stream_host_ip`;
2. UDP 47998-48000 to the same address;
3. everything else from `wg-guests` is dropped.

Both accepts also match `wg0` as the input interface and the main bridge as
the output interface. TCP 47990, the Sunshine web UI, is left out on purpose:
it configures the host, and a guest only needs to stream from it.

The rules' place is guaranteed by the role, not by hand: the filter table is
one ordered list applied with `ensure_order: true`.

## Alternatives considered

- **A separate WireGuard interface outside `LAN`.** Rejected: the boundary
  would be cleaner, because a guest would never match a `LAN` rule in the
  first place. But it needs a second listen port, a second server key and its
  own path through the interface lists, all for one peer.
- **Limiting `AllowedIPs` on the client only.** Rejected: that is client-side
  routing. The peer can change it, so it is not a control.

## Consequences

- **The design fails open.** A guest peer missing from `wg-guests` is an
  ordinary peer with full LAN access, and nothing reports it. The entry in
  `routeros_wg_peers` and the one in `wg-guests` must be added together.
- **The peer exists before its restriction does.** `routeros_interfaces`
  creates the peer, and `routeros_firewall` adds the rules later in the same
  run. A run interrupted in between leaves the guest with full LAN access.
  Deployment rule: the guest's client stays off until (1) the whole run has
  finished, (2) the rule order has been checked and (3) the dead man's switch
  has been disarmed with `--tags clear-rollback`. The third condition is there
  because the backup taken by `routeros_firewall` already contains the peer,
  but not yet its rules.
- **The boundary covers the guest laptop only.** Whoever is logged in to the
  streamed desktop acts from VLAN `main`, with everything that host can reach.
- Replies need no rule of their own: they use the existing
  established/related accept.
- If the streaming host's reservation changes, `routeros_stream_host_ip` must
  follow. Nothing derives it from `routeros_dhcp_leases`.
