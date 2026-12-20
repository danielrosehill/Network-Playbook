---
name: draw-diagram
description: Draw the home network as an editable diagram (ports, VLANs, cables, VMs, Wi-Fi) with the open source homelab-diagram editor, from network.json. Use on "draw my network", "homelab diagram", "network topology picture", "update the network diagram".
---

# Draw the network diagram

`network.json` stays the source of truth. This exports it to a `.homelab.json` project for
[homelab-diagram](https://github.com/Goblinmine/homelab-diagram) (MIT), a browser editor that
arranges the cards, routes the cables and exports PNG or SVG.

## Scripts

`np.py` is at `${CLAUDE_PLUGIN_ROOT}/scripts/np.py`. If that variable is unset because the skill was loaded from a catalogue, use a local clone of `https://github.com/danielrosehill/Network-Playbook`, and `scripts/np.py` there.

## Steps

1. No site yet: run `setup-site`, then `scan-lan`, `probe-infrastructure` and `document-hardware` to fill it. Cables and port positions make the diagram; a bare scan gives unconnected cards.
2. `python3 np.py diagram [--site S]`. It validates the definition, then writes `<site>/diagram/<slug>.homelab.json`.
3. Read `check` in the output: what was guessed or left out. Fix the facts in `network.json` and rerun; don't patch the diagram file.
4. Have the user open the file at <https://goblinmine.github.io/homelab-diagram/> with **Open file…**. Nothing to install; the project is kept in their browser. **Inventory** shows every device and flags duplicate IPs and broken references.
5. They drag cards into place and add rooms or racks (palette → Places), then **Save file** over the one in `diagram/`.
6. To share it: **Export image** with **Redact private details** on. It replaces the domain, SSIDs and public IPs; private IPs and device names stay.

## Updating

Rerun step 2 after any change. It reads the saved file first and keeps positions, hand-drawn routes, areas, notes and icons; everything else is rebuilt from `network.json`, so facts typed only into the editor are lost. Arranged copy saved elsewhere: `--layout <file>`.

## What maps to what

| network.json | Diagram |
|---|---|
| `devices` | cards, with a port row when there is more than one port |
| `hosted_on` | a VM inside its host (one level; deeper guests move up) |
| `cables` | port-to-port cables labelled with the cable ID; optional `speed` (`1G`, `2.5G`, `10G`) sets the width |
| `prefixes` | networks, as VLANs when `vlan` is set |
| `use: trunk` | a port tagged with every VLAN (a guess, listed in `check`) |
| `wireless` | SSIDs on the AP; Wi-Fi links only when there is exactly one AP |
| `services` | apps on a device, rows on a VM |
| `remote_access` | Tailscale membership, Cloudflare tunnel and port forwards |

`credential_ref` values are never exported. MACs and DNS names go into card fields, not onto the card.

## Live editing over MCP (optional)

The downloaded or Docker version has an MCP server, so an agent can build the diagram in the user's open tab; the online version does not. Setup is in the upstream README, "Connect an AI assistant"; how to use the tools is in its `CLAUDE.md`. Use it for diagrams with no `network.json` behind them.

## Sources

Adapted from [homelab-diagram's CLAUDE.md](https://github.com/Goblinmine/homelab-diagram/blob/3c62fbd1ec87530bfddbd39075e645fb3995fbf9/CLAUDE.md) by Goblinmine (MIT).
