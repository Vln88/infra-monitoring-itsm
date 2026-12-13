# Module 02: Zabbix 8.0 Server & OPNsense SNMPv3 Monitoring

## 1. Overview & Server Specs

Deployment of **Zabbix 8.0 LTS** (with **PostgreSQL** and **Nginx**) on `SRV-ZBX-01` inside `VLAN-MGMT` (VLAN 20), plus encrypted **SNMPv3** monitoring for the OPNsense firewall (`FW-VLN-01`).

> **Lab Note:** Throughout this module, `root123!` is used as a simple password across database and SNMPv3 configurations since this is an isolated homelab environment built for learning and testing.

| Parameter | Value |
| :--- | :--- |
| **Hostname** | `srv-zbx-01.vln.local` |
| **OS** | Ubuntu Server 26.04 LTS |
| **IP / VLAN** | `10.10.20.10/24` (`VLAN-MGMT` / VLAN 20) |
| **Gateway / DNS** | `10.10.20.1` (`FW-VLN-01`) |
| **Stack** | Zabbix 8.0 LTS, PostgreSQL, Nginx, PHP-FPM 8.5 |

---

## 2. Zabbix 8.0 & PostgreSQL Setup

All installation, database initialization, and service configuration commands below follow the official [Zabbix Download & Setup Guide](https://www.zabbix.com/download?zabbix=8.0&os_distribution=ubuntu&os_version=26.04&components=server_frontend_agent_2&db=pgsql&ws=nginx) for **Zabbix 8.0 LTS**, **Ubuntu 26.04**, **PostgreSQL**, and **Nginx**.

### 2.1 Package Installation

```bash
wget https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_8.0+ubuntu26.04_all.deb
sudo dpkg -i zabbix-release_latest_8.0+ubuntu26.04_all.deb
sudo apt update

sudo apt install -y \
  zabbix-server-pgsql \
  zabbix-frontend-php \
  php-pgsql \
  zabbix-nginx-conf \
  zabbix-sql-scripts \
  zabbix-agent2 \
  postgresql \
  postgresql-contrib
```

### 2.2 Database Creation & Schema Import

Created the `zabbix` PostgreSQL user and database (password: `root123!`), then imported the default Zabbix 8.0 schema:

```bash
sudo -u postgres createuser --pwprompt zabbix
sudo -u postgres createdb -O zabbix zabbix

zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | PGPASSWORD='root123!' psql -h 127.0.0.1 -U zabbix -d zabbix
```

### 2.3 Service & Web Configuration

1. Set the database credentials in `/etc/zabbix/zabbix_server.conf`:
   ```ini
   DBHost=127.0.0.1
   DBName=zabbix
   DBUser=zabbix
   DBPassword=root123!
   ```
2. Configured `/etc/zabbix/nginx.conf` on port `80` (`srv-zbx-01.vln.local`), removed the default site, and enabled the services:
   ```bash
   sudo rm -f /etc/nginx/sites-enabled/default
   sudo systemctl enable --now zabbix-server zabbix-agent2 nginx php8.5-fpm
   ```
3. After finishing the configuration, accessed the web interface at `http://10.10.20.10`, immediately changed the default `Admin` password (`zabbix`) to `root123!`.

---

## 3. OPNsense SNMPv3 Monitoring (`FW-VLN-01`)

To avoid cleartext SNMPv1/v2c traffic, monitoring was configured using authenticated and encrypted **SNMPv3** (`authPriv`).

### 3.1 OPNsense Net-SNMP Setup

Updated OPNsense to `26.7.11p1` and installed the `os-net-snmp` plugin:
- **General:** Enabled SNMP, left the community string empty, and restricted **Listen IPs** to `10.10.20.1` (`VLAN-MGMT`).
- **SNMPv3 User (`zbx_snmpv3`):** `authPriv` mode with `SHA` authentication (`root123!`), `AES` encryption (`root123!`), and Read-Only permissions.

### 3.2 Firewall Rule (`VLANMGMT`)

Added a pass rule on `VLANMGMT` allowing UDP port `161` only from `SRV-ZBX-01`:

| Action | Interface | Protocol | Source | Destination | Port | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Pass** | `VLANMGMT` | `UDP` | `10.10.20.10/32` | `VLANMGMT address` | `161` (SNMP) | Allow Zabbix SNMPv3 polling |

### 3.3 Verification

Tested SNMPv3 connectivity via CLI from `SRV-ZBX-01`:

```bash
snmpwalk -v3 -l authPriv -u zbx_snmpv3 -a SHA -A 'root123!' -x AES -X 'root123!' 10.10.20.1 sysDescr.0
```

Added `FW-VLN-01` in Zabbix under the `Firewalls` group using the **`OPNsense by SNMP`** template, confirming green SNMP status and active metric collection.

### Validation Screenshots

- **Zabbix 8.0 System Information:**

  ![Zabbix 8.0 System Information](./assets/zabbix-system-info.png)

- **OPNsense SNMPv3 Host Availability (`FW-VLN-01`):**

  ![Zabbix Hosts SNMPv3 Availability](./assets/zabbix-opnsense-snmp.png)

---

## References

- [Zabbix 8.0 Download & Setup Guide](https://www.zabbix.com/download?zabbix=8.0&os_distribution=ubuntu&os_version=26.04&components=server_frontend_agent_2&db=pgsql&ws=nginx)
- [Zabbix Documentation — Debian/Ubuntu Package Installation](https://www.zabbix.com/documentation/current/en/manual/installation/install/packages/debian_ubuntu)
