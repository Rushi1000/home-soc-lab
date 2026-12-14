# Build guide

## 1. Proxmox cluster

- Two Dell OptiPlex nodes plus a Dell EMC T440, joined into one Proxmox VE cluster.
- Management network: VLAN 10 (10.0.10.0/24), trunked through a Cisco SG300.
- Check cluster health with `pvecm status` (3 nodes, quorate).

## 2. Storage

- Imported an existing ZFS RAIDZ2 pool (`tank`, 8x 480 GB SSD).
- Created `tank/vmdata` and added it in Datacenter > Storage as ZFS storage on the T440 only, with thin provisioning on.

## 3. Isolated lab network

On the T440, `/etc/network/interfaces`:

```
auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    bridge-ageing 0
    mtu 9000
```

- `bridge-ports none`: no physical uplink, fully isolated.
- `bridge-ageing 0`: the bridge forgets MAC addresses immediately, so it floods every frame to every port (hub behavior). That lets the IDS see all traffic.
- `mtu 9000`: required by Security Onion's sniffing bond.

Apply with `ifreload -a`.

## 4. VMs

| VM | NICs | Notes |
|---|---|---|
| Security Onion | net0: vmbr0 tag 10 (management) / net1: vmbr1, MTU 9000, firewall off (sniffing) | Standalone install. Mgmt NIC ens18, monitor NIC ens19 |
| Kali | vmbr1 | Installed on VLAN 10 for updates, then moved to vmbr1 |
| Ubuntu | vmbr1 | Installed on VLAN 10 for updates, then moved to vmbr1 |

Disk settings: SCSI, VirtIO SCSI single, discard and SSD emulation on, CPU type `host`.

## 5. Security Onion setup

- Install type: STANDALONE
- Management: static 10.0.10.60/24
- Monitor interface: ens19
- Web access allowed from 10.0.10.0/24
- Verify with `sudo so-status`, then browse to `https://10.0.10.60`
