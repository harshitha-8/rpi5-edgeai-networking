# Protocol Efficacy in Headless Embedded System Initialization (Raspberry Pi 5)

## Abstract
Headless deployment of embedded Linux nodes (e.g., Raspberry Pi 5) shifts system availability from local peripherals to the reliability of early-boot networking and remote administration pathways. This report consolidates a field-tested workflow for establishing and stabilizing Secure Shell (SSH) access on a dynamic LAN, emphasizing (i) link-layer discovery under transient neighbor-cache conditions, (ii) post-Bookworm network configuration using NetworkManager rather than legacy DHCP tooling, and (iii) Wi-Fi power-management controls that materially affect reachability and session persistence.

## Motivation and problem statement
In edge computing and robotics pipelines, the Raspberry Pi 5 is frequently treated as an appliance: it is expected to boot unattended, acquire a usable network identity, and accept remote administration immediately. When this assumption fails—because address assignment is delayed, neighbor resolution stalls, or the wireless interface enters power-save states—the device becomes “functionally absent” even though it is electrically powered and running.

This document focuses on reproducible, operator-facing techniques that reduce time-to-SSH and improve connection persistence without requiring a display, keyboard, or manual intervention at the device.

## System context (Bookworm-era networking)
Raspberry Pi OS 12 (“Bookworm”) uses NetworkManager for DHCP, DNS, and connection orchestration rather than `dhcpcd`, which changes how administrators should reason about boot-time connectivity and persistence. [page:2]  
As a consequence, headless reliability work is best framed in terms of NetworkManager connection profiles, autoconnect semantics, and wireless settings exposed through `nmcli` / `nmtui`. [page:2]

## Link-layer discovery on a dynamic LAN
### Why discovery fails even when the Pi is online
On consumer LANs, operators often rely on a host’s cached neighbor table (ARP/ND equivalents) to “find” a newly booted device. In practice, those entries are opportunistic and time-bounded: if the host has not exchanged frames with the target recently, it may have no mapping to display, and passive inspection yields little.

### Practical discovery workflow (macOS host)
The following sequence prioritizes active stimulation of the LAN over passive observation:

1. Identify the local subnet (e.g., from the active interface IP and mask).
2. Trigger neighbor-table population by sending traffic that induces replies from live nodes (common patterns include broadcast or subnet-scoped probes, depending on network policy).
3. Re-check the neighbor table and correlate candidates by MAC prefix (if known) or by response behavior.
4. Once an IP is identified, move immediately to service-layer validation: `ssh`, `nc -vz <ip> 22`, or equivalent.

Operational note: “No reply” to a broadcast-style probe does not imply failure; what matters is whether the host learned neighbor mappings as a side effect of any replies it *did* receive.

## NetworkManager persistence controls
### Ensure profiles autoconnect at boot
For headless operation, the critical requirement is that the relevant connection profile activates without a user session and without manual confirmation.

Suggested checks on the Raspberry Pi:

- List connections and identify the intended profile:
- Confirm or enforce autoconnect:


If multiple profiles exist (e.g., old SSIDs, transient hotspots, lab networks), consider removing or deprioritizing stale entries so the system does not “successfully connect” to the wrong environment.

## Wi‑Fi power saving and SSH stability
### Why Wi‑Fi power saving is disproportionately harmful in headless mode
In headless service scenarios, brief radio sleep intervals can look like intermittent packet loss at exactly the wrong time: ARP resolution, SSH SYN/SYN-ACK handshakes, and keepalive traffic are sensitive to latency spikes and missed wake windows. The operator experience is typically “it worked once, then vanished,” or “it comes back when a monitor is attached,” which encourages misdiagnosis.

### Disable NetworkManager Wi‑Fi power saving (per profile)
NetworkManager exposes a Wi‑Fi power-saving control in the 802.11 wireless settings. [page:1]  
In the NetworkManager reference, the `powersave` field accepts enumerated values where `2` means “disable Wi‑Fi power saving” and `3` means “enable Wi‑Fi power saving.” [page:1]

Apply the setting to the active Wi‑Fi profile:


Recommendation: after changing power-save behavior, run an unattended soak test (e.g., leave the Pi running headless for several hours) and verify that repeated SSH reconnects behave consistently.

## Diagnostic signaling: interpreting SSH failures
Treat SSH client errors as structured signals, not generic “network is broken” messages:

- **Connection timed out** commonly indicates a reachability failure (routing, L2 neighbor resolution, interface asleep, wrong IP, or upstream filtering).
- **Connection refused** typically implies the host is reachable at L3/L4, but nothing is listening on TCP/22 (e.g., `sshd` disabled, service down, or port blocked locally).
- **Connection reset by peer** is often seen during intentional shutdown/reboot sequences when the server tears down sockets abruptly as services stop.

This separation prevents a common failure mode in troubleshooting: repeatedly changing network configuration when the real problem is simply that SSH is not enabled.

## Minimal headless checklist (operator-facing)
- Confirm the Pi’s address deterministically (router lease table, active scan, or neighbor-table stimulation).
- Confirm SSH is enabled and running:
- Confirm NetworkManager profile activation:

- Disable Wi‑Fi power saving on the relevant profile. [page:1]
- Reboot once, then validate that the device is reachable *without peripherals* and remains reachable across idle periods.

## Scope and reproducibility notes
This report is intentionally written as an operations-oriented technical narrative rather than a formal benchmark study. If you plan to evolve it into a publishable paper, consider adding: (i) measured reconnect latency distributions, (ii) packet captures that show ARP/SSH behavior during Wi‑Fi sleep cycles, and (iii) a controlled comparison of Ethernet vs Wi‑Fi under identical boot scripts.

## License
Choose a license appropriate for your repo (e.g., MIT for code, CC BY 4.0 for text). If mixing code and long-form documentation, consider dual-licensing: one license for software artifacts and one for the report text.

