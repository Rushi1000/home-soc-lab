# Troubleshooting log

Real problems from the build and how I fixed each one.

## 1. New Proxmox node unreachable on the management VLAN

**Symptom:** after installing Proxmox with static IP `10.0.10.52`, the web UI wouldn't load, and pinging the gateway returned `Destination Host Unreachable`.

**Diagnosis:**
- The installer had set the gateway to `192.168.0.1`, which isn't on the 10.0.10.0/24 subnet.
- "Destination Host Unreachable" from the host's own IP means ARP was failing, which is a layer 2 problem. The switch port was a trunk carrying VLAN 10 **tagged**, but Proxmox was sending **untagged** frames, so they landed on the wrong VLAN.

**Fix:** made the bridge VLAN-aware and moved the host IP onto a tagged sub-interface:

```
auto vmbr0
iface vmbr0 inet manual
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094

auto vmbr0.10
iface vmbr0.10 inet static
    address 10.0.10.52/24
    gateway 10.0.10.1
```

**Lesson:** a static IP device often won't show up in a controller's client list (no DHCP lease), so ping and ARP are the real tests.

## 2. Reusing disks that held an old ZFS pool

**Symptom:** the server's 8 SSDs showed ZFS partitions, but no storage was available to Proxmox.

**Diagnosis:** `zpool import` found an existing RAIDZ2 pool named `tank` holding 369 GB of backups from a previous install.

**Fix:** imported the pool instead of wiping it, created a dataset for VM disks (`zfs create tank/vmdata`), and added it as ZFS storage restricted to that node.

**Lesson:** always run `zpool import` before wiping disks that show ZFS partitions.

## 3. Security Onion setup failed: monitor interface wouldn't join the bond

**Symptom:** setup ended with "Install had a problem". `/root/errors.log` contained only `Connection activation failed: Unknown error`, and `bond0` was DOWN.

**Diagnosis:** the NetworkManager log showed the real cause:

```
mtu: failure to set MTU ... mtu greater than device maximum
attaching bond port ens19: failed
```

Security Onion sets its sniffing bond to jumbo frames (MTU 9000), but the Proxmox virtio NIC defaults to a maximum of 1500.

**Fix (on the Proxmox host):**

```
# /etc/network/interfaces: add to the isolated lab bridge
iface vmbr1 inet manual
    ...
    mtu 9000

qm set 107 --net1 virtio=<MAC>,bridge=vmbr1,mtu=9000
qm reboot 107
```

After the reboot `bond0` came up, and `sudo so-checkin` finished the configuration that had been skipped.

**Lesson:** generic error messages ("Unknown error") rarely contain the answer. The service's own log usually does.

## 4. Installer lost its place after pasting into the console

**Symptom:** the Ubuntu install appeared to restart and dropped to a login prompt, and the account didn't exist.

**Diagnosis:** pasting into the web console sent stray keystrokes that interrupted the installer at the profile step, so the OS was written to disk without the user account or hostname.

**Fix:** booted with `init=/bin/bash` from GRUB, remounted root read-write, created the user with `useradd -m -s /bin/bash -G sudo`, set the password and hostname, then rebooted.

**Lesson:** type credentials by hand in VM consoles, because clipboard paste through noVNC is unreliable.
