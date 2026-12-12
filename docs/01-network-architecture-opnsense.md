# 01 — Network Architecture, VLAN Segmentation, and Firewalling (Hyper-V & OPNsense)

## 1. Objective
Deploy a segmented, isolated virtual network infrastructure on **Hyper-V** to host a full monitoring, observability, and ITSM stack (**Zabbix 8.0**, **Grafana**, **GLPI**). Inter-VLAN routing, least-privilege firewalling, and internal DNS resolution are handled by **OPNsense**.

---

## 2. Topology and IP Addressing Plan

The architecture relies on an internal virtual switch (`vSwitch-VLN-LAN`) configured as an **802.1Q Trunk** connected to the `FW-VLN-01` firewall, isolating administration, monitoring, and IT production traffic under the internal **`vln.local`** domain.

| Role / Hostname | OS / Platform | Interface / VLAN | IP Address | Gateway | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`FW-VLN-01`** (WAN) | OPNsense 26.7 | `hn0` (Default Switch) | DHCP | Hyper-V NAT | Outbound Internet access (updates & repositories) |
| **`FW-VLN-01`** (Native LAN) | OPNsense 26.7 | `hn1` (Native VLAN 1) | `10.10.1.1/24` | — | Lab administration network |
| **`FW-VLN-01`** (VLAN-IT) | OPNsense 26.7 | `vlan01` (Tag 10) | `10.10.10.1/24` | — | Application & ITSM segment gateway |
| **`FW-VLN-01`** (VLAN-MGMT) | OPNsense 26.7 | `vlan02` (Tag 20) | `10.10.20.1/24` | — | Monitoring segment gateway |
| **`ADM-VLN-01`** | Windows 11 | VLAN 1 (Native) | `10.10.1.2/24` | `10.10.1.1` | Isolated administration workstation (GUI / SSH) |
| **`SRV-ZBX-01`** *(planned)* | Linux Server | VLAN 20 (`VLAN-MGMT`) | `10.10.20.10/24` | `10.10.20.1` | Zabbix 8.0 Server + PostgreSQL |
| **`SRV-GRF-01`** *(planned)* | Linux Server | VLAN 10 (`VLAN-IT`) | `10.10.10.15/24` | `10.10.10.1` | Grafana Observability Server |
| **`SRV-GLPI-01`** *(planned)* | Linux Server | VLAN 10 (`VLAN-IT`) | `10.10.10.20/24` | `10.10.10.1` | GLPI ITSM & Asset Management Server |

---

## 3. Hyper-V Virtualization Setup

### 3.1 Virtual Switches
* **`Default Switch` (External/NAT):** Provides outbound Internet connectivity to OPNsense's WAN interface (`hn0`) without exposing internal lab subnets to the physical host network.
* **`vSwitch-VLN-LAN` (Private):** Fully isolates internal lab traffic between the firewall, administration workstation, and Linux servers.

### 3.2 802.1Q Trunk Port Configuration
The LAN network adapter of `FW-VLN-01` is configured in **Trunk** mode via PowerShell on the Hyper-V host so it can carry untagged management traffic (`VLAN 1`) alongside tagged subnet traffic (`VLAN 10` and `VLAN 20`):

```powershell
$lan = Get-VMNetworkAdapter -VMName "FW-VLN-01" | Where-Object { $_.SwitchName -eq "vSwitch-VLN-LAN" }
Set-VMNetworkAdapterVlan -VMNetworkAdapter $lan -Trunk -AllowedVlanIdList "10,20" -NativeVlanId 1
Get-VMNetworkAdapterVlan -VMName "FW-VLN-01"
```

---

## 4. OPNsense Configuration (`FW-VLN-01`)

### 4.1 VLAN Segmentation and Interfaces
* **VLAN Devices (`Interfaces > Devices > VLAN`):**
  * `vlan01`: Parent `hn1`, Tag `10`, Description `VLAN-IT`.
  * `vlan02`: Parent `hn1`, Tag `20`, Description `VLAN-MGMT`.
* **Interface Assignments & Static Addressing (`Interfaces > Assignments`):**
  * `LAN` (`hn1`): `10.10.1.1/24` with DHCP server enabled (`10.10.1.100` – `10.10.1.200`).
  * `VLANIT` (`vlan01`): `10.10.10.1/24`.
  * `VLANMGMT` (`vlan02`): `10.10.20.1/24`.

### 4.2 Inter-VLAN Firewall Policy (`Firewall > Rules`)
Enforcing least-privilege traffic filtering across zones:

| Interface | Action | Protocol | Source | Destination | Dest. Port | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`LAN`** | Pass | Any | `LAN network` | `any` | `any` | Full administrative access from `ADM-VLN-01` |
| **`VLANIT`** | Pass | TCP | `10.10.10.15/32` | `10.10.20.10/32` | `HTTP (80)` | Grafana API queries to Zabbix |
| **`VLANIT`** | Pass | Any | `VLANIT network` | `any` | `any` | DNS resolution and package repository updates |
| **`VLANMGMT`** | Pass | TCP | `10.10.20.10/32` | `10.10.10.20/32` | `HTTP (80)` | Automated incident ticket creation (Zabbix -> GLPI) |
| **`VLANMGMT`** | Pass | Any | `VLANMGMT network` | `any` | `any` | DNS resolution and package repository updates |

### 4.3 Internal DNS Resolution (`Unbound DNS`)
Configured static `A` records under **Services > Unbound DNS > Overrides** for the internal **`vln.local`** domain:
* `srv-zbx-01.vln.local` -> `10.10.20.10`
* `srv-grf-01.vln.local` -> `10.10.10.15`
* `srv-glpi-01.vln.local` -> `10.10.10.20`

---

## 5. Network Validation Checks
* **Hyper-V Trunk Verification:** `Get-VMNetworkAdapterVlan -VMName "FW-VLN-01"` confirms `Mode : Trunk` with `VlanList : 1,10,20`.
* **Routing & Interface Status:** OPNsense diagnostics confirm `up` status and active local routes for gateways `10.10.1.1`, `10.10.10.1`, and `10.10.20.1`.
* **Internal DNS Resolution from `ADM-VLN-01`:**

```cmd
nslookup srv-zbx-01.vln.local 10.10.1.1
# Expected output: Address: 10.10.20.10
```

### Validation Screenshots

* **Hyper-V 802.1Q Trunk Configuration:**

  ![Hyper-V Trunk](./assets/hyperv-trunk.png)

* **OPNsense VLAN Interface Assignments:**

  ![OPNsense VLANs](./assets/opnsense-vlans.png)

* **Inter-VLAN Firewall Rules:**

  ![Firewall Rules](./assets/opnsense-firewall-rules.png)

* **Internal DNS Resolution (`vln.local`):**

  ![DNS Validation](./assets/dns-nslookup.png)
