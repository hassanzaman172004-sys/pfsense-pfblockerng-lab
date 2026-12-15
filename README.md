# Week 2 Internship Task — ITSimplera Solution: pfSense Firewall, pfBlockerNG & LAN WebGUI Hardening

## Internship & Task Overview
- **Program:** ITSimplera Solution Internship
- **Task:** Week 2 — Network Security & Firewall Hardening with **pfSense** and **pfBlockerNG**
- **Lab Environment:** pfSense Firewall (`192.168.1.1`) and Kali Linux Client (`192.168.1.100`)

Configured DNS-based ad/tracker sinkholing (**DNSBL**), regional IP blocking (**GeoIP**) with live alert verification, and granular **LAN WebGUI (`TCP/443`)** access control.

---

## Lab Environment & Components

| Component | IP / Identifier | Role & Configuration |
| :--- | :--- | :--- |
| **pfSense Firewall** | `192.168.1.1` (LAN) | Firewall, DNS Resolver, pfBlockerNG host, and WebGUI (`TCP/443`) |
| **Kali Linux Client** | `192.168.1.100` | Test and administration host for DNSBL, GeoIP block, and WebGUI checks |
| **DNSBL Sinkhole IP** | `10.10.10.1` | Sinkhole address returned for blocked domains (`ADs_Basic` / `StevenBlack_ADs`) |
| **GeoIP Alias / Table** | `pfB_Europe_v4` / `pfB_pfB_Europe_v4_v4` | European GeoIP block alias validated against `2.16.16.0/24` |

---

## Implementation & Verification

### 1. DNSBL Sinkhole Configuration & Validation
- Enabled **pfBlockerNG** and configured **DNSBL** with sinkhole IP `10.10.10.1` and active ad/tracker feeds (`ADs_Basic` / `StevenBlack_ADs`).
- Reloaded pfBlockerNG so DNS resolution enforces sinkholing for blocked domains.
- Verified via `nslookup` from Kali (`192.168.1.100`) that blocked domains resolve to `10.10.10.1` and appear under **DNSBL Block** in **Firewall > pfBlockerNG > Reports > Alerts**.

![DNSBL Sinkhole nslookup](screenshots/01-dnsbl-nslookup.png)

### 2. GeoIP Blocking (`pfB_Europe_v4`) & Alert Verification
- Configured `pfB_Europe_v4` under **Firewall > pfBlockerNG > IP > IPv4** and checked **Diagnostics > Tables** to confirm active CIDR entries (`2.16.16.0/24`).
- Cleared stale firewall states where needed and ran `ping -c 3 2.16.16.0` from Kali (`192.168.1.100`), confirming **100% packet loss**.
- Verified the **Block** log entry in **Firewall > pfBlockerNG > Reports > Alerts** for `192.168.1.100` to `2.16.16.0` (`2.16.16.0/24`, GeoIP: `AT`) alongside **DNSBL Block** entries.

![GeoIP Ping 100% Packet Loss](screenshots/02-geoip-ping-block.png)
![pfBlockerNG Block and DNSBL Alerts](screenshots/03-pfblockerng-alerts.png)

### 3. Granular LAN WebGUI Access Control (`TCP/443`)
- Configured ordered rules on **Firewall > Rules > LAN** and clicked **Apply Changes**:
  - **Pass (`IPv4 TCP`):** Source `192.168.1.100` to Destination `LAN address`, Port `443 (HTTPS)` (`Allow WebGUI from Kali 192.168.1.100`).
  - **Block (`IPv4 TCP`):** Source `LAN subnets` to Destination `LAN address`, Port `443 (HTTPS)` placed directly underneath so top-down evaluation permits `192.168.1.100` first.
  - Kept `pfB_Europe_v4` and `pfB_pfB_Europe_v4_v4` rules positioned above `Default allow LAN to any rule`.
- Verified `https://192.168.1.1` remains reachable from `192.168.1.100` while unauthorized `LAN subnets` traffic on `TCP/443` hits the block rule below it.

![Final LAN Firewall Rules](screenshots/04-lan-firewall-rules.png)

---

## Key Takeaways
- **Top-Down Rule Precedence:** Specific administrative allow rules (`192.168.1.100` on `TCP/443`) must sit above broader subnet block rules (`LAN subnets` on `TCP/443`) so permitted management hosts are not blocked first.
- **Table & State Hygiene:** Verifying active prefixes in **Diagnostics > Tables** (`2.16.16.0/24`) and clearing stale states ensures accurate testing and alert logging.
