# Home SOC Lab: Attack, Detect, Investigate

A self-built Security Operations Center running on a 3-node Proxmox cluster. An attacker VM (Kali) targets a victim VM (Ubuntu) on an isolated network, and Security Onion watches every packet, raises alerts, and keeps the evidence for investigation.

> Built to practice the real SOC analyst workflow end to end: generate malicious traffic, detect it, and investigate it down to the packet.

![Security Onion catching an nmap vulnerability scan: 359 alerts, 344 critical/high](screenshots/02-alerts-overview-359-alerts.jpg)

## Architecture

```
                     Home network (Omada)
                              |
                   Cisco SG300 (VLAN 10 trunk)
                              |
        +---------------------+---------------------+
        |                     |                     |
     PXM01                 PXM02               Dell EMC T440
   (OptiPlex)            (OptiPlex)          Xeon 4214, 62 GB RAM
                                              8x SSD ZFS RAIDZ2
                                                    |
                          +-------------------------+----------------+
                          |                                          |
                vmbr0 (VLAN-aware)                      vmbr1 (isolated lab, no uplink)
                mgmt VLAN 10: 10.0.10.0/24              hub mode (bridge-ageing 0), MTU 9000
                          |                                          |
               Security Onion mgmt (ens18)          +----------------+----------------+
               10.0.10.60                           |                |                |
                                                  Kali         Ubuntu victim    Security Onion
                                               (attacker)                      sniffing NIC (ens19/bond0)
```

| Component | Role | Specs |
|---|---|---|
| Proxmox VE 9 cluster | Hypervisor, 3 nodes | 2x Dell OptiPlex + Dell EMC T440 |
| ZFS pool `tank` | VM storage | 8x 480 GB enterprise SSD, RAIDZ2 |
| Security Onion 3.5 (Standalone) | IDS, NSM, log search, PCAP | 8 vCPU, 24 GB RAM, 300 GB |
| Kali Linux | Attacker | 4 vCPU, 8 GB RAM |
| Ubuntu Server | Victim | 2 vCPU, 4 GB RAM |

## How it works

- **Isolation:** the lab bridge `vmbr1` has no physical port, so attack traffic can never reach the real network.
- **Visibility:** `vmbr1` runs with `bridge-ageing 0`, which makes the Linux bridge flood every frame to every port like a hub. Security Onion's monitor NIC sees all lab traffic without needing port mirroring.
- **Detection stack:** Suricata (signature alerts), Zeek (connection, DNS, HTTP and SSH metadata), full packet capture, and the Security Onion console for alert triage, hunting and cases.

## Attack scenarios

| # | Attack | Tool | What Security Onion shows |
|---|---|---|---|
| 1 | Port and vulnerability scan | `nmap --script=default,vuln` | 359 Suricata alerts in 22 seconds, 344 critical/high |
| 2 | SSH brute force | `hydra` | _to be filled in_ |
| 3 | _next scenario_ | | |

Details and screenshots for each one go in [docs/attacks.md](docs/attacks.md).

## Build notes

- [docs/build.md](docs/build.md): how the lab was built, step by step
- [docs/troubleshooting.md](docs/troubleshooting.md): the problems I hit and how I fixed them
- [configs/](configs/): sanitized config snippets

## Skills demonstrated

Proxmox clustering and quorum · Linux bridging and 802.1Q VLAN tagging · ZFS storage · Network security monitoring (Suricata, Zeek) · Packet analysis · Incident investigation · Troubleshooting with system logs

## Disclaimer

All attacks run only inside an isolated lab I own. Don't scan or attack networks you don't have permission to test.
