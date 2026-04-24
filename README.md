# Kali Linux Dual NIC Network Fix on Proxmox

## Environment

- **Hypervisor:** Proxmox VE
- **VM:** Kali Linux (2025.3)
- **NICs:** Two virtual network interfaces
  - `eth0` — bridged to `vmbr0` — WAN / internet-facing (192.x.x.x)
  - `eth1` — bridged to `vmbr2` — LAN / internal network (10.x.x.x)
- **Network Manager:** NetworkManager (nmcli)

---

## Problem

When assigning an IP to `eth1` (internal/LAN), internet access through `eth0` (WAN) would break. Removing the `eth1` IP and rebooting restored internet.

**Root cause:** Linux was seeing two possible default routes (one per interface) and routing all traffic through the wrong one — or both were conflicting. Additionally, `/etc/network/interfaces` only contained the loopback entry — NetworkManager was managing both interfaces but had never actually configured either one, leaving them with no IPs and no routes.

---

## Diagnosis

### Step 1 — Check interface state

```bash
ip a
```

Both `eth0` and `eth1` showed `state UP` at the link layer but had no IP addresses assigned.

### Step 2 — Check NetworkManager connections

```bash
nmcli connection show
```

Output showed only one ethernet connection ("Wired connection 1") with `--` under the DEVICE column, meaning it was not active or bound to an interface.

### Step 3 — Check routing table

```bash
ip route show
```

Returned **blank** — no routes existed at all. This confirmed NetworkManager had never configured the interfaces.

### Step 4 — Check interfaces file

```bash
cat /etc/network/interfaces
```

File only contained the loopback entry. `eth0` and `eth1` were not defined here — NetworkManager was fully in control.

### Step 5 — Confirm link layer is up

```bash
ip link show
```

Both `eth0` and `eth1` confirmed as `UP` at layer 2. Problem was purely at layer 3 (no IPs, no routes).

---

## Fix

### Step 1 — Create WAN connection on eth0 (DHCP)

```bash
nmcli connection add type ethernet ifname eth0 con-name "WAN" ipv4.method auto
nmcli connection up "WAN"
```

This creates a DHCP-configured connection on `eth0`, which pulls a 192.x.x.x IP and sets the default gateway automatically.

### Step 2 — Create LAN connection on eth1 (static, no gateway)

Replace `10.x.x.x/24` with your actual internal IP and subnet.

```bash
nmcli connection add type ethernet ifname eth1 con-name "LAN" \
  ipv4.method manual \
  ipv4.addresses "10.x.x.x/24" \
  ipv4.gateway "" \
  ipv4.never-default yes

nmcli connection up "LAN"
```

**Key flags:**
- `ipv4.gateway ""` — explicitly sets no gateway on this interface
- `ipv4.never-default yes` — tells NetworkManager to never use `eth1` as the default route, even if it receives one

### Step 3 — Verify

```bash
ip route show
```

Expected output:

```
default via 192.168.x.1 dev eth0
10.x.x.0/24 dev eth1 proto kernel scope link src 10.x.x.x
```

- One default route only, through `eth0`
- `eth1` has a local route for the internal subnet only
- No route conflict

```bash
ip a
```

- `eth0` should show a 192.x.x.x address
- `eth1` should show your 10.x.x.x address

---

## Why `ipv4.never-default yes` Matters

Without this flag, if `eth1` ever receives a gateway (via DHCP or misconfiguration), NetworkManager could add a second default route. Linux uses route metrics to pick between them, and it may not pick `eth0`. Setting `never-default yes` prevents `eth1` from ever being a candidate for the default route regardless of what it receives.

---

## Connections persist across reboots

NetworkManager stores these connections in `/etc/NetworkManager/system-connections/`. They will come back up automatically on reboot. No further configuration needed.

To verify saved connections:

```bash
nmcli connection show
```

To check a specific connection's config:

```bash
nmcli connection show "LAN"
nmcli connection show "WAN"
```
