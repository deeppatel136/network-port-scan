# Task 1: Local Network Reconnaissance & Open Port Analysis

## Objective
Perform active network reconnaissance on a local `/24` subnet using Nmap to discover live hosts, enumerate open TCP ports and running services, and evaluate potential network security risks.

## Tools Used
- **Nmap 7.993:** Host discovery, TCP SYN stealth scanning (`-sS`), and service/version detection (`-sV`).
- **Wireshark:** Packet capture inspection of TCP `SYN`, `SYN/ACK`, and `RST` handshakes *(Optional)*.

## Methodology
1. **Network Identification:** Identified the local workstation's private IPv4 address (`[WORKSTATION_IP]`) and subnet mask (`255.255.255.0`), defining the target `/24` CIDR range (`[SUBNET_RANGE]/24`).
2. **TCP SYN & Version Scan:** Executed `nmap -sS -sV -oN scan_results.txt [SUBNET_RANGE]/24` with Administrator privileges to send raw half-open SYN probes across 256 IP addresses.
3. **Result Enumeration & Risk Assessment:** Analyzed the 7 live hosts discovered, identified active network and database services, and mapped each open port to its associated security exposure and mitigation strategy.

## Discovered Hosts & Open Ports

Out of 256 IP addresses scanned, **7 hosts were active**. Five mobile/client devices (`[CLIENT_IP_1]` – `[CLIENT_IP_5]`) returned `RST` packets across all 1,000 scanned ports (zero open TCP ports). Two hosts exposed active services:

| Host Identifier | Device / Vendor | Open / Filtered Ports | Protocol | Service & Version |
| :--- | :--- | :--- | :--- | :--- |
| `[GATEWAY_IP]` | ZTE F670L GPON Router (`gpon.net`) | `23` *(filtered)* | TCP | Telnet (blocked by firewall) |
| `[GATEWAY_IP]` | ZTE F670L GPON Router (`gpon.net`) | `53` *(open)* | TCP | PowerDNS Recursor 4.8.8 |
| `[GATEWAY_IP]` | ZTE F670L GPON Router (`gpon.net`) | `80` *(open)* | TCP | Router Web Admin Interface (HTTP) |
| `[GATEWAY_IP]` | ZTE F670L GPON Router (`gpon.net`) | `443` *(open)* | TCP | Router Web Admin Interface (HTTPS / `ssl/tcpwrapped`) |
| `[WORKSTATION_IP]` | Local Windows Workstation | `135` *(open)* | TCP | Microsoft Windows RPC (`msrpc`) |
| `[WORKSTATION_IP]` | Local Windows Workstation | `139` *(open)* | TCP | NetBIOS Session Service (`netbios-ssn`) |
| `[WORKSTATION_IP]` | Local Windows Workstation | `445` *(open)* | TCP | Microsoft-DS / SMB File Sharing |
| `[WORKSTATION_IP]` | Local Windows Workstation | `1521` *(open)* | TCP | Oracle TNS Listener 11.2.0.2.0 |
| `[WORKSTATION_IP]` | Local Windows Workstation | `5432` *(open)* | TCP | PostgreSQL Database |
| `[WORKSTATION_IP]` | Local Windows Workstation | `8080` *(open)* | TCP | Oracle XML DB Enterprise Edition `httpd` |
| `[WORKSTATION_IP]` | Local Windows Workstation | `8081` *(open)* | TCP | Apache `httpd` |
| `[WORKSTATION_IP]` | Local Windows Workstation | `8090` *(open)* | TCP | Custom/Local Web Service (`tcpwrapped`) |

## Service & Security Risk Analysis

| Port & Service | Host | Security Risk | Recommended Mitigation |
| :--- | :--- | :--- | :--- |
| **Port 23 (Telnet)** *(Filtered)* | `[GATEWAY_IP]` | Telnet transmits credentials in plaintext. Although currently filtered, misconfiguration could allow unauthorized CLI access. | Ensure Telnet remains permanently disabled in router firmware; use SSH if remote CLI is ever needed. |
| **Port 53 (DNS)** | `[GATEWAY_IP]` | Exposed DNS recursors can be abused for DNS cache poisoning or amplification attacks if accessible from the WAN. | Confirm port 53 is bound strictly to the LAN interface and blocked on the WAN firewall. |
| **Port 80 (HTTP)** | `[GATEWAY_IP]` | Unencrypted router login page exposes admin credentials to local network sniffing (MITM). | Enforce HTTPS-only login on port 443 and disable plain HTTP management access. |
| **Ports 135, 139, 445 (RPC / NetBIOS / SMB)** | `[WORKSTATION_IP]` | High-value targets on Windows networks for enumeration, credential relay attacks, and lateral movement. | Set the Windows network profile to **Public** when on untrusted Wi-Fi, disable SMBv1, and restrict SMB via Windows Defender Firewall. |
| **Ports 1521 & 5432 (Oracle & PostgreSQL)** | `[WORKSTATION_IP]` | Local development databases are listening on the network interface (`0.0.0.0`), exposing them to brute-force or unauthenticated access from other LAN devices. | Bind database listeners strictly to `127.0.0.1` (`localhost`) unless external LAN connections are actively required. |
| **Ports 8080, 8081, 8090 (HTTP Servers)** | `[WORKSTATION_IP]` | Local web servers (Oracle XML DB, Apache) may expose default admin consoles or unpatched development endpoints to the local network. | Restrict firewall rules to `localhost` and shut down unused web services when not developing. |

## Key Takeaways
- **Stealth Scanning (`-sS`):** Nmap sent `SYN` packets and analyzed responses without completing the 3-way TCP handshake—identifying open ports via `SYN/ACK`, closed ports via `RST` (seen on the 5 mobile devices), and firewall-blocked ports via `filtered` status (Port 23 on the gateway).
- **Attack Surface Awareness:** Running local database and web servers (Oracle, PostgreSQL, Apache) during development often binds services to all network interfaces by default, making host-based firewall rules and `localhost` binding essential.
