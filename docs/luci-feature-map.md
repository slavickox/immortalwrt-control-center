# LuCI feature map

This companion repository maps everyday LuCI configuration to a simpler control-center UX. The UI must discover capabilities from the router; it must never assume an optional package, interface, radio, or switch driver exists.

## Design rules
- Read live state before rendering editable controls.
- Distinguish detected state, proposed changes, and committed state.
- Use UCI as the configuration source of truth; use ubus/rpcd for runtime state and actions.
- Validate on both client and router. Never expose unrestricted shell execution.
- Group related UCI changes into one transaction and provide an explicit review step.
- For network changes, use timed apply/confirm with automatic rollback if connectivity is lost.
- Never present sample values as live values. Use explicit demo fixture mode only.
- Hide unsupported features instead of showing controls that cannot work on the target.

## Navigation and LuCI coverage
| Control Center | LuCI area | Main configuration/data |
|---|---|---|
| Dashboard | Status / Overview | board, uptime, load, memory, storage, network devices |
| Network / Interfaces | Network / Interfaces | network UCI; network.interface runtime status |
| Network / Devices | Network / Devices | bridges, ports, MTU, link state |
| Network / VLAN | Network / Switch or DSA | swconfig on legacy ath79; bridge VLAN filtering on DSA |
| Network / DHCP & DNS | Network / DHCP and DNS | dhcp UCI, dnsmasq leases, host records |
| Network / Routes | Network / Routing | static routes and route table |
| Wi-Fi / Radios | Network / Wireless | wireless UCI, radio capabilities, channel scan |
| Wi-Fi / SSIDs | Network / Wireless | AP interfaces, encryption, network binding |
| Clients | Status / Associated Stations and DHCP | leases, ARP/neighbours, hostapd station data |
| Firewall / Zones | Network / Firewall | firewall zones and forwarding |
| Firewall / Port forwards | Network / Firewall | redirect sections (DNAT) |
| Firewall / Traffic rules | Network / Firewall | rule sections |
| QoS | Network / SQM | sqm UCI, tc runtime statistics |
| Services | System / Startup | init.d service state and enablement |
| System / General | System / System | hostname, timezone, time, NTP |
| System / Administration | System / Administration | password change, SSH/Dropbear settings |
| System / Software | System / Software | opkg/apk package manager, package availability |
| System / Startup | System / Startup | init scripts and boot state |
| System / Scheduled tasks | System / Scheduled Tasks | cron |
| System / Mount points | System / Mount Points | block/mount configuration and runtime mounts |
| System / LED configuration | System / LED Configuration | LED triggers and devices |
| System / Backup | System / Backup / Flash Firmware | config archive, restore, sysupgrade |

## Router discovery
At first connection, collect a read-only capability profile:
1. ubus call system board
2. ubus call system info
3. ubus call network.interface dump
4. ubus call network.device status
5. ubus call network.wireless status
6. Query hostapd client data where supported by installed hostapd ubus objects.
7. Query DHCPv4/v6 leases where available.
8. Query service state and installed optional packages.
9. Read network, wireless, dhcp, firewall, and system UCI configuration.
10. Detect optional packages such as sqm-scripts, miniupnpd, mwan3, statistics, and block-mount.

The backend should normalize results into stable API objects. The frontend must not parse raw UCI text.

## Archer C2 v3 constraints
The current target is TP-Link Archer C2 v3 on ImmortalWrt 25.12-SNAPSHOT, ath79/generic, QCA9563, 64 MB RAM and 8 MB flash. This is a legacy swconfig target, not a modern DSA assumption.
- Detect switch ports and CPU port from swconfig output; never hardcode port numbers from another board revision.
- Keep the existing br-lan bridge name. Do not confuse a bridge device with VLAN ID 1.
- Keep package footprint small. Avoid large monitoring stacks or heavyweight web dependencies on the router.
- CAKE/SQM may exceed practical CPU capacity. Treat it as optional and require throughput/latency tests before enabling.
- Wi-Fi encryption and channel options must come from actual radio/driver capabilities.
- Do not offer unsupported 5 GHz channels or channel widths.
- Avoid exposing router administration on WAN by default.

## UX patterns
Network changes: show old value to new value, warn if management address or route changes, apply with a 90-second confirmation window, and roll back unless the user confirms the new connection.
Wi-Fi changes: present radio capabilities first, then SSIDs belonging to that radio. Warn when a selected cipher or mode is unsupported. Offer a short rollback window.
Firewall changes: use guided forms for zones, forwards, and traffic rules. Show direction and source/destination zone in plain language. Warn before exposing a LAN service to WAN.
System maintenance: backups must be downloadable before firmware operations. Firmware upgrade requires image validation and a compatibility check. Never automate a flash based only on a filename.

## Backend boundary
The browser must never call ubus directly. A small router-side service should expose a narrow authenticated API through rpcd/ubus ACLs. The service must:
- bind to LAN only;
- authenticate users and enforce CSRF protection;
- allowlist supported operations and UCI sections;
- reject arbitrary commands and arbitrary file paths;
- validate IP addresses, ports, VLAN IDs, SSIDs, and firewall references;
- return structured errors and transaction IDs;
- log administrative changes without recording secrets;
- support apply/confirm/rollback for connectivity-sensitive changes.

No live router writes are implemented in this repository yet. The UI is a prototype until this backend exists.

## Project decision — 2026-12-31

The standalone **Centrum LuCI** overview is removed from the primary application navigation. Its scope is retained as an engineering backlog and will be implemented as native task-focused sections of the control center.

### Implementation backlog
- **Router integration and authentication:** authenticated backend session, admin password change, CSRF protection, narrowly scoped API and rpcd/ubus ACLs.
- **Dashboard:** replace illustrative values with live ubus/sysfs/network measurements and visibly distinguish unavailable data.
- **Network and VLAN:** detect the actual ath79/swconfig switch topology before exposing port assignment; do not assume fixed port numbers. Support tagged/untagged membership and safe preview/rollback.
- **DNS:** allow up to four explicitly validated resolver addresses, display active versus configured resolvers, and preserve automatic DHCP DNS mode.
- **Wi-Fi:** read driver/hostapd capabilities before offering security modes; avoid settings unsupported by ath9k/ath10k-ct on this device.
- **Operations:** UCI transaction preview, timed rollback, explicit confirmation for disruptive changes, and audit log.
- **Compatibility constraints:** Archer C2 v3 (ath79/generic, QCA9563, 64 MB RAM, 8 MB flash, legacy swconfig). Keep runtime and package footprint small; no arbitrary shell/ubus endpoint from the browser.

### Acceptance criteria
- No mock values are presented as live router status.
- Configuration changes are validated before commit and recoverable through rollback.
- VLAN wizard is driven by detected switch topology.
- DNS supports up to four resolvers and validates IPv4/IPv6 input.
- Password updates are performed only through an authenticated router-side API.
- Mobile navigation remains compact and the primary workflow stays within native sections.

## Project decision — 2026-12-31

The standalone **Centrum LuCI** overview is removed from the primary application navigation. Its scope is retained as an engineering backlog and will be implemented as native task-focused sections of the control center.

### Implementation backlog
- **Router integration and authentication:** authenticated backend session, admin password change, CSRF protection, narrowly scoped API and rpcd/ubus ACLs.
- **Dashboard:** replace illustrative values with live ubus/sysfs/network measurements and visibly distinguish unavailable data.
- **Network and VLAN:** detect the actual ath79/swconfig switch topology before exposing port assignment; do not assume fixed port numbers. Support tagged/untagged membership and safe preview/rollback.
- **DNS:** allow up to four explicitly validated resolver addresses, display active versus configured resolvers, and preserve automatic DHCP DNS mode.
- **Wi-Fi:** read driver/hostapd capabilities before offering security modes; avoid settings unsupported by ath9k/ath10k-ct on this device.
- **Operations:** UCI transaction preview, timed rollback, explicit confirmation for disruptive changes, and audit log.
- **Compatibility constraints:** Archer C2 v3 (ath79/generic, QCA9563, 64 MB RAM, 8 MB flash, legacy swconfig). Keep runtime and package footprint small; no arbitrary shell/ubus endpoint from the browser.

### Acceptance criteria
- No mock values are presented as live router status.
- Configuration changes are validated before commit and recoverable through rollback.
- VLAN wizard is driven by detected switch topology.
- DNS supports up to four resolvers and validates IPv4/IPv6 input.
- Password updates are performed only through an authenticated router-side API.
- Mobile navigation remains compact and the primary workflow stays within native sections.

## Project decision — 2026-12-31

The standalone **Centrum LuCI** overview is removed from the primary application navigation. Its scope is retained as an engineering backlog and will be implemented as native task-focused sections of the control center.

### Implementation backlog
- **Router integration and authentication:** authenticated backend session, admin password change, CSRF protection, narrowly scoped API and rpcd/ubus ACLs.
- **Dashboard:** replace illustrative values with live ubus/sysfs/network measurements and visibly distinguish unavailable data.
- **Network and VLAN:** detect the actual ath79/swconfig switch topology before exposing port assignment; do not assume fixed port numbers. Support tagged/untagged membership and safe preview/rollback.
- **DNS:** allow up to four explicitly validated resolver addresses, display active versus configured resolvers, and preserve automatic DHCP DNS mode.
- **Wi-Fi:** read driver/hostapd capabilities before offering security modes; avoid settings unsupported by ath9k/ath10k-ct on this device.
- **Operations:** UCI transaction preview, timed rollback, explicit confirmation for disruptive changes, and audit log.
- **Compatibility constraints:** Archer C2 v3 (ath79/generic, QCA9563, 64 MB RAM, 8 MB flash, legacy swconfig). Keep runtime and package footprint small; no arbitrary shell/ubus endpoint from the browser.

### Acceptance criteria
- No mock values are presented as live router status.
- Configuration changes are validated before commit and recoverable through rollback.
- VLAN wizard is driven by detected switch topology.
- DNS supports up to four resolvers and validates IPv4/IPv6 input.
- Password updates are performed only through an authenticated router-side API.
- Mobile navigation remains compact and the primary workflow stays within native sections.

## UI cleanup — 2026-12-31

- Usunięto powielony blok WAN/LAN/interfejsów z zakładki Sieć.
- Dodano cztery pola DNS IPv4 z walidacją i pomijaniem pustych pól.
- Zapis DNS pozostaje lokalnym podglądem; brak komunikacji z routerem i brak zmian w jego konfiguracji.
- Kreator VLAN nadal oczekuje na rzeczywisty odczyt portów swconfig; nie wolno zakładać numeracji portów.
