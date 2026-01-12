# Secure Enterprise Network Architecture Implementation

## 📌 Project Overview
This project demonstrates the design and simulation of a secure multi-site enterprise network using **Cisco Packet Tracer**. It simulates a real-world scenario connecting a Headquarters (HQ) and a Branch office securely over a simulated ISP WAN, incorporating remote access for Work-from-Home users.

## 🛠️ Technologies & Protocols Used
* **Routing:** Static Routing (Simulated ISP Connectivity)
* **VPN:** IPsec Site-to-Site VPN (Confidentiality between HQ & Branch)
* **Device Hardening:** SSHv2 with Local Authentication
* **Remote Access:** Wireless connectivity for Remote Users
* **Switching:** VLANs and Basic Layer 2 Configuration

## 📸 Project Screenshots

### 1. Network Topology
![Network Topology](screenshots/topology.png)
*(Note: Rename your screenshot file to topology.png or update this link)*

### 2. VPN Status Verification
![VPN Status](screenshots/vpn-status.png)
*Evidence of encrypted traffic between sites.*

### 3. Secure SSH Access
![SSH Access](screenshots/ssh-access.png)
*Remote management via SSH instead of insecure Telnet.*

### 4. Routing Table
![Routing Table](screenshots/routing.png)
*Static routing configuration for WAN connectivity.*

## 🚀 How to Run
1.  Ensure you have **Cisco Packet Tracer** installed.
2.  Clone this repository.
3.  Open the `.pkt` file.
4.  Test connectivity by pinging from Branch PC to HQ Server.

---
*Designed by: Ravindu (USJ Undergraduate)*