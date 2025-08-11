# Wireshark Network Traffic Analysis – Task 5

## 📌 Objective
Capture live network traffic using Wireshark, identify different protocols, analyze packet details, and export findings in multiple formats for documentation and troubleshooting.

---

## 🛠 Tools Used
- **Wireshark** (latest version)
- **Npcap** (Windows packet capture driver)
- **Command Prompt / Terminal** (to generate traffic)

---

## 📂 Repository Structure
Wireshark-Network-Traffic-Analysis/
├── capture.pcap # Full packet capture file
├── screenshots/ # Screenshots of analysis
├── packets_txt/ # Exported packets in plain text format
│ ├── dns_packet.txt
│ ├── http_packet.txt
│ └── icmp_packet.txt
├── protocol_report.txt # Summary of protocols found
└── README.md # Project documentation


---

## 📡 Capture Methodology
1. **Installed Wireshark & Npcap**
2. Enabled **Promiscuous Mode** for full traffic capture
3. Generated traffic:
   - **DNS** → `nslookup google.com`
   - **HTTP** → Visit http://example.com
   - **HTTPS** → Visit https://openai.com
   - **ICMP** → `ping 8.8.8.8`
4. Applied **Capture Filter**:
5. 5. Captured for ~2 minutes and stopped recording.

---

## 🔍 Analysis
- Used **Display Filters**:
- `dns` – DNS queries/responses
- `http` – HTTP requests/responses
- `tcp.flags.syn == 1` – TCP handshakes
- `icmp` – Ping requests/replies
- Viewed:
- **Protocol Hierarchy** – to see percentage of each protocol
- **Conversations** – to identify endpoints and connections
- **Endpoints** – IPs involved in the communication

---

## 📊 Protocols Found
| Protocol | Usage |
|----------|-------|
| DNS      | Domain name resolution |
| HTTP     | Unsecured web requests |
| HTTPS    | Encrypted web requests |
| ICMP     | Network connectivity check |
| TCP      | Reliable transport for HTTP/HTTPS |

---

## 📤 Exported Files
- **`.pcap`** → Full capture
- **`.txt`** → Interesting packet details (readable without Wireshark)
- **Screenshots** → Analysis visuals

---

## 📌 Observations
- DNS queries resolved domains to multiple IP addresses (IPv4 & IPv6).
- HTTP requests displayed full headers; HTTPS was encrypted but showed TLS handshake.
- ICMP replies confirmed connectivity to Google DNS (8.8.8.8).
- TCP handshakes followed the SYN → SYN-ACK → ACK pattern.


<img width="1920" height="1020" alt="wireshark" src="https://github.com/user-attachments/assets/edf6b3f1-6c18-4797-9946-f6f61e5ac5bb" />


<img width="1920" height="1020" alt="udp capturing" src="https://github.com/user-attachments/assets/f6cca62e-634c-4c6c-8692-ae60939167c9" />


<img width="1920" height="1020" alt="icmp capturing" src="https://github.com/user-attachments/assets/941f9b7c-477b-4c22-9356-c424a3bda4ec" />


<img width="1920" height="1020" alt="http" src="https://github.com/user-attachments/assets/8cc87663-cb4f-423e-a5cd-80a9556fc147" />


<img width="1920" height="1020" alt="tcp handshake" src="https://github.com/user-attachments/assets/6574c3a7-fcaf-4422-84f5-dddf53998cdc" />


<img width="1920" height="1020" alt="tcp capturing" src="https://github.com/user-attachments/assets/c02ec14f-e4fc-4507-952e-3a6253360769" />


<img width="1920" height="1020" alt="dns" src="https://github.com/user-attachments/assets/5a1e1b5e-40c5-46a6-86ae-f7bff05e6630" />


<img width="1920" height="782" alt="top conversations" src="https://github.com/user-attachments/assets/e65518e9-7032-4dc0-838f-195bd1efc0a6" />


<img width="1920" height="1020" alt="protocol heirarchy" src="https://github.com/user-attachments/assets/340b6237-f4b1-40a1-812b-9840150c700d" />


<img width="1918" height="782" alt="endpoint" src="https://github.com/user-attachments/assets/3d909d6a-6c53-4d58-9dde-aa7c487f40c9" />



<img width="1482" height="762" alt="cmd" src="https://github.com/user-attachments/assets/b9dfe17c-8c79-4ae1-8de2-e830fd648d73" />




