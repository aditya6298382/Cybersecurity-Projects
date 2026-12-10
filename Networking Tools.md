## Project 1: Packet Sniffing & HTTP Credential Capture
* **Tool Used**: Wireshark
* **Objective**: captured and analyzed live network traffic to identify unencrypted login requests over HTTP.
* **Key Findings**: Intercepted plaintext credentials ('uid=adminpassw=admin') on a test login page ('testfire.net') demonstrating why HTTPS encryption is critical for protecting user data.

![Wireshark HTTP Packet Capture](IMG_5485.jpeg)




## Project 2: Local Network Audit 

* **Tool**: Angry IP Scanner on macOS  
* **Target Scope**: `192.168.1.0/24` (Home Local Area Network)  
* **Focus Areas**: Host Discovery, Port identification, acknowledging MAC addresses , Risk Remediation

---
1. Objective

Conduct an authorized active reconnaissance and IP discovery audit on a local `/24` subnet to map all connected endpoints, identify  network services, analyze MAC address, and recommend defensive hardening measures.

---
2. Methodology & Scanner Configuration
* Network Interface: `en0` (`192.168.1.13/24`), scanning 254 usable host addresses (`192.168.1.1` – `192.168.1.254`) while skipping network (`.0`) and broadcast (`.255`) IDs.
* Thread & Probe Tuning: Configured 100 max threads with a 20 ms delay and 3 ping probes per host (`Java Built-in`, 2000 ms timeout) to balance scan speed with gateway stability.

---

3. Discovered collected Inventory

Hardware-specific MAC octets are masked (`XX`) for privacy.

| IP Address | Status | Ping | Hostname | Open Ports | MAC Address | MAC Vendor | Device Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `192.168.1.1` | Green | 4 ms | `[n/a]` | **80 (HTTP)** | `7C:A9:XX:XX:XX:XX` | Syrotech | Router |
| `192.168.1.4` | Blue | 3 ms | `[n/a]` | `[n/a]` | `6A:F8:XX:XX:XX:XX` | `[n/a]` | Mobile (Randomized MAC) |
| `192.168.1.8` | Blue | 4 ms | `LAPTOP-8PFDMBVN.local` | `[n/a]` | `28:39:XX:XX:XX:XX` | Cyber TAn | Windows Laptop |
| `192.168.1.10` | Blue | 42 ms | `[n/a]` | `[n/a]` | `46:DC:XX:XX:XX:XX` | `[n/a]` | Mobile (Power-Save) |
| `192.168.1.11` | Blue | 8 ms | `Android-3.local` | `[n/a]` | `FC:19:XX:XX:XX:XX` | Xiaomi | Android Smartphone |
| `192.168.1.13` | Blue | 0 ms | `Adityas-MacBook-Air.local` | `[n/a]` | `9A:E0:XX:XX:XX:XX` | `[n/a]` | macOS (Host) |

**Raw captured output of my local network scan (.txt) format:**

<img width="1092" height="192" alt="Screenshot 2026-12-11 at 12 56 48 AM" src="https://github.com/user-attachments/assets/9aa2d4ef-d071-4224-ab2a-d72cc2131771" />

---

4. Security Findings & Remediation

### Finding 1: Unencrypted Administrative Web Interface (`192.168.1.1`)
* Observation: The Syrotech gateway exposes **Port 80 (HTTP)** on the local subnet.
* Risk: Any sensitive login credentials transmitted over HTTP travel in plaintext, exposing them to credential sniffing by malicious actors on the same local network.
* Remediation: Enable **HTTPS (Port 443)** management if supported by the router firmware,replace default labled credentials, and verify that remote WAN management is disabled.

### Finding 2: MAC Address Randomization Impact on Asset Tracking
* Observation: Three active hosts (`.4`, `.10`, `.13`) returned `[n/a]` for OUI vendor resolution. Inspecting the second hexadecimal character (`A`, `6`, `A`) confirms locally administered (randomized) MAC addresses.

### Finding 3: Device Verification
* Observation: All 6 discovered endpoints were mapped to authorized household devices, confirming zero unauthorized devices on the subnet.

