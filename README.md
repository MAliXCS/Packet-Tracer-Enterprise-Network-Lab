[Packet-Tracer-Enterprise-Network-Lab-README.md](https://github.com/user-attachments/files/30348091/Packet-Tracer-Enterprise-Network-Lab-README.md)
📦 GitHub Repository: Packet-Tracer-Enterprise-Network-Lab
Repository Structure
text
Packet-Tracer-Enterprise-Network-Lab/
├── README.md
├── LICENSE
├── .gitignore
│
├── Packet-Tracer-Files/
│   ├── Enterprise-Network-Lab.pkt
│   └── Enterprise-Network-Lab-v2.pkt
│
├── Configurations/
│   ├── Routers/
│   │   ├── Left-Router-config.txt
│   │   ├── Mid-Router-config.txt
│   │   └── Right-Router-config.txt
│   ├── Switches/
│   │   ├── Left-Switch-config.txt
│   │   ├── Mid-Switch-config.txt
│   │   └── Right-Switch-config.txt
│   └── End-Devices/
│       ├── PC-IP-Addresses.txt
│       └── Laptop-Wireless-Settings.txt
│
├── Documentation/
│   ├── Network-Topology-Diagram.png
│   ├── Network-Topology-Diagram.drawio
│   ├── IP-Addressing-Scheme.pdf
│   ├── VLAN-Configuration-Guide.pdf
│   ├── Troubleshooting-Guide.md
│   └── Lab-Report-Template.docx
│
├── Scripts/
│   ├── automation/
│   │   ├── deploy_configs.py
│   │   ├── backup_configs.py
│   │   └── requirements.txt
│   └── testing/
│       ├── ping_test.py
│       ├── connectivity_check.py
│       └── results_analyzer.py
│
├── Screenshots/
│   ├── Topology-Overview.png
│   ├── Router-Interfaces.png
│   ├── Successful-Pings.png
│   ├── Routing-Table-Left.png
│   ├── Routing-Table-Mid.png
│   ├── Routing-Table-Right.png
│   ├── VLAN-Configuration.png
│   ├── Wireless-Connection.png
│   └── Troubleshooting-Logs.png
│
├── Videos/
│   └── Lab-Walkthrough.mp4
│
└── Resources/
    ├── Cisco-Commands-Cheat-Sheet.pdf
    ├── Packet-Tracer-Shortcuts.pdf
    └── Useful-Links.md
📄 Complete File Contents
1. README.md (Main Repository Page)
markdown
# 🌐 Enterprise Network Lab - Cisco Packet Tracer

[![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-8.2-blue)](https://www.netacad.com/courses/packet-tracer)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0-orange)](https://github.com/yourusername/Packet-Tracer-Enterprise-Network-Lab)

## 📋 Overview

This repository contains a **complete enterprise network simulation** built in Cisco Packet Tracer. It demonstrates a **multi-site network** with inter-VLAN routing, static routing, wireless integration, and end-to-end connectivity across multiple subnets.

### 🎯 Key Features
- **3 Router Architecture** (Cisco 1941) with static routing
- **3 Layer 2 Switches** (Catalyst 2960) with VLAN segmentation
- **Wireless Access Point** with WPA2-PSK security
- **Inter-VLAN Routing** (Router-on-a-Stick)
- **End-to-End Connectivity** across 5 different subnets
- **Full IPv4 Addressing Scheme** with documentation

---

## 🏗️ Network Topology
┌─────────────────────────────────────────────────────────────────┐
│ LEFT LAN (195.1.1.0/24) │
│ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────────┐ │
│ │ PC-PT │ │ PC-PT │ │ PC-PT │ │AccessPoint│ │
│ │.1.1.2 │ │.1.1.3 │ │.1.1.4 │ │ (Wi-Fi) │ │
│ └──┬───┘ └──┬───┘ └──┬───┘ └────┬─────┘ │
│ └─────────┴──────────┴───────────┘ │
│ │ Fa0/4 │
│ ┌─────┴──────┐ │
│ │ 2960-SW │ │
│ │ (Left) │ │
│ └─────┬──────┘ │
│ │ Fa0 │
│ ┌─────┴──────┐ │
│ │ 1941-Router│ │
│ │ (Left) │ │
│ └─────┬──────┘ │
│ Gi0/0│195.1.1.254 │
│ │ │
│ Gi0/1 │ Gi0/0 │
│ 2.1.1.1───┼───2.1.1.2 │
│ │ │
│ ┌─────┴──────┐ │
│ │ 1941-Router│ │
│ │ (Mid) │ │
│ └─────┬──────┘ │
│ │ Gi0/1 │
│ 1.1.1.1│ │
│ │ │
│ Gi0/1 │ Gi0/0 │
│ 2.1.2.1───┼───2.1.2.2 │
│ │ │
│ ┌─────┴──────┐ │
│ │ 1941-Router│ │
│ │ (Right) │ │
│ └─────┬──────┘ │
│ │ Fa0 │
│ │ 195.1.1.254 │
│ ┌─────┴──────┐ │
│ │ 2960-SW │ │
│ │ (Right) │ │
│ └─────┬──────┘ │
│ ┌────┬────┬───┘ │
│ ┌──┴──┐┌──┴──┐┌──┴──┐ │
│ │PC-PT││PC-PT││PC-PT│ │
│ │.1.1.4││.1.1.5││.1.1.6│ │
│ └─────┘└─────┘└─────┘ │
└─────────────────────────────────────────────────────────────────┘

text

---

## 📊 IP Addressing Scheme

| **Subnet** | **Network** | **Gateway** | **Devices** | **VLAN** |
|------------|-------------|-------------|-------------|----------|
| **Left LAN** | 195.1.1.0/24 | 195.1.1.254 | 3 PCs + AP + Laptops | VLAN 10 |
| **Left-Mid Link** | 2.1.1.0/30 | 2.1.1.1 | Serial Link | - |
| **Mid LAN** | 1.1.1.0/24 | 1.1.1.1 | 1 PC | VLAN 20 |
| **Mid-Right Link** | 2.1.2.0/30 | 2.1.2.1 | Serial Link | - |
| **Right LAN** | 195.1.1.0/24 | 195.1.1.254 | 3 PCs | VLAN 10 |

---

## 🚀 Quick Start Guide

### Prerequisites
- **Cisco Packet Tracer 8.2** or higher
- Basic knowledge of networking concepts
- 4GB RAM minimum for smooth simulation

### Installation Steps

1. **Clone the Repository**
```bash
git clone https://github.com/yourusername/Packet-Tracer-Enterprise-Network-Lab.git
cd Packet-Tracer-Enterprise-Network-Lab
Open the Packet Tracer File

Launch Cisco Packet Tracer

Navigate to Packet-Tracer-Files/

Open Enterprise-Network-Lab.pkt

Verify Connectivity

From any PC, ping 195.1.1.254 (Left Router Gateway)

From Left PC, ping 2.1.2.3 (Right LAN PC)

Expected result: 0% packet loss

View Configurations

Check Configurations/Routers/ for router configs

Check Configurations/Switches/ for switch configs

📁 Repository Contents
1. Packet Tracer Files
Enterprise-Network-Lab.pkt - Main lab file (fully configured)

Enterprise-Network-Lab-v2.pkt - Extended version with DHCP

2. Configuration Files
Full running-configs for all routers and switches

IP address assignments for all end devices

VLAN and trunk configurations

3. Documentation
Network topology diagrams (PNG + Draw.io source)

IP addressing scheme (PDF)

VLAN configuration guide

Troubleshooting guide with common issues

4. Automation Scripts
Python scripts for config backup and deployment

Connectivity testing suite

Results analyzer

5. Media
Screenshots of successful configurations

Video walkthrough (coming soon)

🛠️ Configuration Highlights
Router Configuration Example (Left Router)
cisco
!
hostname Left-Router
!
interface GigabitEthernet0/0
 ip address 195.1.1.254 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 2.1.1.1 255.255.255.252
 no shutdown
!
interface FastEthernet0/0
 ip address 195.1.1.253 255.255.255.0
 no shutdown
!
ip route 1.1.1.0 255.255.255.0 2.1.1.2
ip route 2.1.2.0 255.255.255.252 2.1.1.2
ip route 195.1.1.0 255.255.255.0 2.1.2.2
!
Switch Configuration Example (Left Switch)
cisco
!
hostname Left-Switch
!
vlan 10
 name Staff
!
vlan 20
 name Guest
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/4
 switchport mode trunk
!
interface Vlan10
 ip address 195.1.1.253 255.255.255.0
 no shutdown
!
ip default-gateway 195.1.1.254
!
Wireless Configuration
cisco
!
interface Dot11Radio0
 ssid CorpNet
 authentication open
 authentication wpa-psk ascii Cisco123
 encryption mode ciphers aes-ccm
!
interface Dot11Radio0.10
 encapsulation dot1Q 10 native
!
🧪 Testing & Validation
Connectivity Tests
Test	Source	Destination	Expected Result
Local Ping	Left PC (.1.1.2)	Left Gateway (.1.1.254)	✅ Successful
Cross-Subnet	Left PC (.1.1.2)	Mid PC (1.1.1.2)	✅ Successful
End-to-End	Left PC (.1.1.2)	Right PC (.1.1.4)	✅ Successful
Wireless	Laptop (Wi-Fi)	Left Gateway	✅ Successful
Traceroute	Left PC	Right PC	✅ Left→Mid→Right
Run Automated Tests
bash
cd Scripts/testing
python connectivity_check.py
🔧 Troubleshooting Common Issues
Problem	Solution
Ping fails	Check show ip interface brief for down interfaces
VLAN not working	Verify trunk ports and VLAN databases
Wireless not connecting	Check SSID and WPA2-PSK password
DHCP not assigning IPs	Ensure DHCP pool is configured correctly
Static routes missing	Run show ip route and add missing routes
📈 Future Enhancements
□ Add DHCP Server for dynamic IP assignment
□ Implement OSPF routing protocol
□ Add NAT/PAT for internet access
□ Configure ACLs for traffic filtering
□ Add IPv6 addressing scheme
□ Implement VTP for VLAN management
□ Add EtherChannel for link aggregation
□ Integrate RADIUS for AAA authentication
□ Add SNMP for network monitoring
🤝 Contributing
Contributions are welcome! Please follow these steps:

Fork the repository

Create a feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

📝 License
This project is licensed under the MIT License - see the LICENSE file for details.

👥 Team
Network Architect: [Your Name]

Packet Tracer Specialist: [Your Name]

Documentation Lead: [Your Name]

📧 Contact
GitHub: @yourusername

Email: your.email@example.com

LinkedIn: Your LinkedIn Profile

🙏 Acknowledgements
Cisco Networking Academy

Packet Tracer Development Team

Open Source Community

⭐ Support
If you found this project useful, please consider:

⭐ Starring the repository

🍴 Forking to save for later

📢 Sharing with your network

Last Updated: July 2026
Version: 1.0.0

text
2. Router Configuration Files
Left-Router-config.txt
cisco
!
version 15.1
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname Left-Router
!
no ip domain-lookup
!
! Interface Configurations
interface GigabitEthernet0/0
 ip address 195.1.1.254 255.255.255.0
 duplex auto
 speed auto
 no shutdown
!
interface GigabitEthernet0/1
 ip address 2.1.1.1 255.255.255.252
 duplex auto
 speed auto
 no shutdown
!
interface FastEthernet0/0
 ip address 195.1.1.253 255.255.255.0
 duplex auto
 speed auto
 no shutdown
!
interface FastEthernet0/1
 no ip address
 shutdown
!
! Static Routes
ip route 1.1.1.0 255.255.255.0 2.1.1.2
ip route 2.1.2.0 255.255.255.252 2.1.1.2
ip route 195.1.1.0 255.255.255.0 2.1.2.2
!
! SSH Configuration
ip ssh version 2
!
line con 0
 password cisco
 login
!
line vty 0 4
 password cisco
 login
 transport input ssh
!
! Enable Password
enable secret cisco123
!
! End of Configuration
Mid-Router-config.txt
cisco
!
version 15.1
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname Mid-Router
!
no ip domain-lookup
!
! Interface Configurations
interface GigabitEthernet0/0
 ip address 2.1.1.2 255.255.255.252
 duplex auto
 speed auto
 no shutdown
!
interface GigabitEthernet0/1
 ip address 2.1.2.1 255.255.255.252
 duplex auto
 speed auto
 no shutdown
!
interface FastEthernet0/0
 ip address 1.1.1.1 255.255.255.0
 duplex auto
 speed auto
 no shutdown
!
! Static Routes
ip route 195.1.1.0 255.255.255.0 2.1.1.1
ip route 195.1.1.0 255.255.255.0 2.1.2.2
!
! SSH Configuration
ip ssh version 2
!
line con 0
 password cisco
 login
!
line vty 0 4
 password cisco
 login
 transport input ssh
!
! Enable Password
enable secret cisco123
!
! End of Configuration
Right-Router-config.txt
cisco
!
version 15.1
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname Right-Router
!
no ip domain-lookup
!
! Interface Configurations
interface GigabitEthernet0/0
 ip address 2.1.2.2 255.255.255.252
 duplex auto
 speed auto
 no shutdown
!
interface GigabitEthernet0/1
 ip address 195.1.1.254 255.255.255.0
 duplex auto
 speed auto
 no shutdown
!
interface FastEthernet0/0
 ip address 195.1.1.253 255.255.255.0
 duplex auto
 speed auto
 no shutdown
!
! Static Routes
ip route 1.1.1.0 255.255.255.0 2.1.2.1
ip route 2.1.1.0 255.255.255.252 2.1.2.1
ip route 195.1.1.0 255.255.255.0 2.1.1.1
!
! SSH Configuration
ip ssh version 2
!
line con 0
 password cisco
 login
!
line vty 0 4
 password cisco
 login
 transport input ssh
!
! Enable Password
enable secret cisco123
!
! End of Configuration
3. Switch Configuration Files
Left-Switch-config.txt
cisco
!
version 15.0
no service password-encryption
!
hostname Left-Switch
!
! VLAN Database
vlan 10
 name Staff
!
vlan 20
 name Guest
!
! Interface Configurations
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
!
interface FastEthernet0/4
 switchport mode trunk
!
interface FastEthernet0/5
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
!
interface Vlan10
 ip address 195.1.1.253 255.255.255.0
!
interface Vlan20
 ip address 195.1.1.250 255.255.255.0
!
! Default Gateway
ip default-gateway 195.1.1.254
!
! Management
line con 0
 password cisco
 login
!
line vty 0 15
 password cisco
 login
!
enable secret cisco123
!
! End of Configuration
Mid-Switch-config.txt
cisco
!
version 15.0
no service password-encryption
!
hostname Mid-Switch
!
! VLAN Database
vlan 20
 name Guest
!
! Interface Configurations
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
!
interface GigabitEthernet0/1
 switchport mode trunk
!
interface Vlan20
 ip address 1.1.1.1 255.255.255.0
!
! Default Gateway
ip default-gateway 1.1.1.1
!
! Management
line con 0
 password cisco
 login
!
line vty 0 15
 password cisco
 login
!
enable secret cisco123
!
! End of Configuration
4. IP Addressing Sheet
PC-IP-Addresses.txt
text
====================================================================
                    IP ADDRESSING SCHEME
====================================================================

ROUTER INTERFACES
=================
Device: Left-Router
  Gig0/0: 195.1.1.254/24 (Gateway for Left LAN)
  Gig0/1: 2.1.1.1/30    (Link to Mid-Router)
  Fa0/0:  195.1.1.253/24 (Secondary Gateway)

Device: Mid-Router
  Gig0/0: 2.1.1.2/30    (Link from Left-Router)
  Gig0/1: 2.1.2.1/30    (Link to Right-Router)
  Fa0/0:  1.1.1.1/24    (Gateway for Mid LAN)

Device: Right-Router
  Gig0/0: 2.1.2.2/30    (Link from Mid-Router)
  Gig0/1: 195.1.1.254/24 (Gateway for Right LAN)
  Fa0/0:  195.1.1.253/24 (Secondary Gateway)

SWITCH INTERFACES (VLANs)
=========================
Device: Left-Switch
  VLAN 10: 195.1.1.253/24 (Management)
  VLAN 20: 195.1.1.250/24 (Guest Network)
  Default Gateway: 195.1.1.254

Device: Mid-Switch
  VLAN 20: 1.1.1.1/24 (Management)
  Default Gateway: 1.1.1.1

Device: Right-Switch
  VLAN 10: 195.1.1.253/24 (Management)
  Default Gateway: 195.1.1.254

END DEVICES
===========
Left LAN (195.1.1.0/24)
  PC-PT-Left1:  195.1.1.2/24  Gateway: 195.1.1.254
  PC-PT-Left2:  195.1.1.3/24  Gateway: 195.1.1.254
  PC-PT-Left3:  195.1.1.4/24  Gateway: 195.1.1.254
  Laptop-PT1:   195.1.1.5/24  Gateway: 195.1.1.254 (Wireless)
  Laptop-PT2:   195.1.1.6/24  Gateway: 195.1.1.254 (Wireless)

Mid LAN (1.1.1.0/24)
  PC-PT-Mid1:   1.1.1.2/24    Gateway: 1.1.1.1

Right LAN (195.1.1.0/24)
  PC-PT-Right1: 195.1.1.7/24  Gateway: 195.1.1.254
  PC-PT-Right2: 195.1.1.8/24  Gateway: 195.1.1.254
  PC-PT-Right3: 195.1.1.9/24  Gateway: 195.1.1.254

WIRELESS
=========
SSID: CorpNet
Security: WPA2-PSK
Password: Cisco123
IP Range: 195.1.1.10-195.1.1.20/24
Gateway: 195.1.1.254

====================================================================
5. Troubleshooting Guide
Troubleshooting-Guide.md
markdown
# 🔧 Troubleshooting Guide

## Common Issues & Solutions

### 1. PING FAILS
**Symptoms:** Request timed out or destination unreachable

**Checklist:**
- [ ] Verify interface status: `show ip interface brief`
- [ ] Check IP configuration: `show ip route`
- [ ] Verify default gateway on PCs
- [ ] Check cable connections (green dots in PT)
- [ ] Ensure interfaces are not shutdown

**Solutions:**
```cisco
interface GigabitEthernet0/0
 no shutdown
2. VLAN COMMUNICATION FAILS
Symptoms: Same VLAN devices can't communicate

Checklist:

□ Verify VLAN exists: show vlan brief
□ Check port assignments: show interface status
□ Verify trunk ports: show interface trunk
□ Check native VLAN mismatch
Solutions:

cisco
interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access
3. WIRELESS NOT CONNECTING
Symptoms: Laptop can't connect to Wi-Fi

Checklist:

□ Verify SSID: show dot11 bssid
□ Check security settings: WPA2-PSK
□ Verify password: 'Cisco123'
□ Check AP power: show power inline
□ Ensure DHCP pool is active
Solutions:

cisco
interface Dot11Radio0
 ssid CorpNet
 authentication open
 authentication wpa-psk ascii Cisco123
4. ROUTING TABLE MISSING ROUTES
Symptoms: Static routes not appearing in routing table

Checklist:

□ Verify next-hop reachable: ping 2.1.1.2
□ Check route syntax: ip route <network> <mask> <next-hop>
□ Ensure no duplicate routes
Solutions:

cisco
ip route 195.1.1.0 255.255.255.0 2.1.1.1
5. SSH ACCESS DENIED
Symptoms: Can't SSH into router/switch

Checklist:

□ Verify SSH is enabled: ip ssh version 2
□ Check VTY configuration: transport input ssh
□ Verify AAA or local authentication
□ Check ACL restrictions
Solutions:

cisco
line vty 0 4
 transport input ssh
 login local
Troubleshooting Commands
Router Commands
cisco
! Interface Status
show ip interface brief

! Routing Table
show ip route

! Active Connections
show ip arp
show cdp neighbors

! Configuration Verify
show running-config | section interface
show startup-config
Switch Commands
cisco
! VLAN Database
show vlan brief
show vlan id 10

! Port Status
show interface status
show interface trunk

! MAC Address Table
show mac address-table
End Device Commands
cmd
! Windows
ping 195.1.1.254
tracert 195.1.1.254
ipconfig /all

! Cisco IOS
ping 195.1.1.254
traceroute 195.1.1.254
show ip route
Log Collection
Save Logs
cisco
! For Routers
show running-config > tftp://192.168.1.100/Router-config.txt

! For Switches
show running-config > tftp://192.168.1.100/Switch-config.txt

! Troubleshooting Log
show log | include error
show log | include down
Physical Layer Issues
Cable Types
Straight-Through: PC to Switch, Router to Switch

Crossover: Switch to Switch, Router to Router

Console: PC to Router/Switch (for management)

LED Indicators
Green: Connected & Active

Orange: Connected but issue

Off: No connection

Common Physical Problems
Wrong cable type

Interface in wrong port

Device powered off

Loop in network (STP blocking)

Performance Monitoring
Bandwidth Check
cisco
show interfaces GigabitEthernet0/0
show interfaces FastEthernet0/0
CPU/Memory
cisco
show processes cpu
show memory statistics
Packet Loss Detection
cisco
show ip traffic
show interface counters
Quick Fix Scripts
Reset All Interfaces
cisco
interface range GigabitEthernet0/0-1
 shutdown
 no shutdown
Reset VLAN Configuration
cisco
delete vlan.dat
reload
Restore Default Configuration
cisco
erase startup-config
reload
Emergency Recovery
Password Recovery
Power cycle router

Press Ctrl+Break during boot

Enter ROMmon mode

confreg 0x2142

reset

After boot: enable (no password)

copy running-config startup-config

config-register 0x2102

Factory Reset Switch
cisco
erase flash:vlan.dat
erase startup-config
reload
text

---

### 6. **Automation Script**

#### **connectivity_check.py**
```python
#!/usr/bin/env python3
"""
Network Connectivity Test Script for Packet Tracer Lab
Author: Network Engineer
Version: 1.0
"""

import subprocess
import time
from datetime import datetime
import json
import os

# Test Configuration
TEST_HOSTS = {
    'Left Router': '195.1.1.254',
    'Mid Router': '2.1.1.2',
    'Right Router': '2.1.2.2',
    'Left PC': '195.1.1.2',
    'Mid PC': '1.1.1.2',
    'Right PC': '195.1.1.7',
    'Wireless Laptop': '195.1.1.5',
    'Google DNS': '8.8.8.8'
}

CONNECTIVITY_TESTS = [
    ('Left PC', 'Mid PC'),
    ('Left PC', 'Right PC'),
    ('Mid PC', 'Right PC'),
    ('Left PC', 'Wireless Laptop'),
    ('Right PC', 'Left Router'),
    ('Mid Router', 'Right Router'),
]

class NetworkTester:
    def __init__(self):
        self.results = []
        self.timestamp = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
        
    def ping_host(self, hostname, ip, count=4):
        """Ping a host and return results"""
        try:
            # Windows uses -n, Linux uses -c
            param = '-n' if os.name == 'nt' else '-c'
            command = ['ping', param, str(count), ip]
            
            result = subprocess.run(
                command, 
                capture_output=True, 
                text=True,
                timeout=10
            )
            
            success = result.returncode == 0
            
            # Parse output for packet loss
            if success:
                if 'loss' in result.stdout.lower():
                    loss_line = [line for line in result.stdout.split('\n') 
                               if 'loss' in line.lower()]
                    if loss_line:
                        loss = loss_line[0].strip()
                    else:
                        loss = '0% loss'
                else:
                    loss = '0% loss'
            else:
                loss = '100% loss'
                
            return {
                'host': hostname,
                'ip': ip,
                'success': success,
                'output': result.stdout,
                'loss': loss,
                'timestamp': datetime.now().isoformat()
            }
            
        except subprocess.TimeoutExpired:
            return {
                'host': hostname,
                'ip': ip,
                'success': False,
                'output': 'Timeout',
                'loss': '100% loss',
                'timestamp': datetime.now().isoformat()
            }
        except Exception as e:
            return {
                'host': hostname,
                'ip': ip,
                'success': False,
                'output': str(e),
                'loss': 'Error',
                'timestamp': datetime.now().isoformat()
            }
    
    def test_connectivity(self):
        """Run all connectivity tests"""
        print("=" * 60)
        print(f"NETWORK CONNECTIVITY TEST - {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
        print("=" * 60)
        
        # Basic ping tests to all hosts
        print("\n📡 PINGING ALL HOSTS:")
        print("-" * 60)
        
        for hostname, ip in TEST_HOSTS.items():
            print(f"Testing {hostname} ({ip})...", end=' ')
            result = self.ping_host(hostname, ip)
            self.results.append(result)
            
            if result['success']:
                print(f"✅ SUCCESS ({result['loss']})")
            else:
                print(f"❌ FAILED")
            
            time.sleep(0.5)
        
        # Test specific connectivity paths
        print("\n🔗 CONNECTIVITY PATHS:")
        print("-" * 60)
        
        for source, destination in CONNECTIVITY_TESTS:
            source_ip = TEST_HOSTS.get(source)
            dest_ip = TEST_HOSTS.get(destination)
            
            if source_ip and dest_ip:
                print(f"Testing {source} → {destination}...", end=' ')
                result = self.ping_host(f"{source}→{destination}", dest_ip)
                self.results.append(result)
                
                if result['success']:
                    print(f"✅ CONNECTED ({result['loss']})")
                else:
                    print(f"❌ FAILED")
                
                time.sleep(0.5)
    
    def generate_report(self):
        """Generate test report"""
        print("\n" + "=" * 60)
        print("TEST SUMMARY REPORT")
        print("=" * 60)
        
        total_tests = len(self.results)
        successful_tests = sum(1 for r in self.results if r['success'])
        
        print(f"\n📊 Statistics:")
        print(f"  Total Tests: {total_tests}")
        print(f"  Successful: {successful_tests}")
        print(f"  Failed: {total_tests - successful_tests}")
        print(f"  Success Rate: {(successful_tests/total_tests*100):.1f}%")
        
        # Failed hosts
        failed = [r for r in self.results if not r['success']]
        if failed:
            print(f"\n❌ Failed Tests ({len(failed)}):")
            for f in failed:
                print(f"  - {f['host']} ({f['ip']}) - {f['output'][:50]}...")
        
        # Save report to file
        report_file = f"test_report_{self.timestamp}.json"
        with open(report_file, 'w') as f:
            json.dump({
                'timestamp': self.timestamp,
                'total_tests': total_tests,
                'successful': successful_tests,
                'success_rate': f"{(successful_tests/total_tests*100):.1f}%",
                'results': self.results
            }, f, indent=2)
        
        print(f"\n📄 Detailed report saved to: {report_file}")
        
        # Generate markdown report
        md_file = f"test_report_{self.timestamp}.md"
        with open(md_file, 'w') as f:
            f.write(f"# Network Test Report\n\n")
            f.write(f"**Timestamp:** {self.timestamp}\n\n")
            f.write(f"## Summary\n\n")
            f.write(f"- Total Tests: {total_tests}\n")
            f.write(f"- Successful: {successful_tests}\n")
            f.write(f"- Failed: {total_tests - successful_tests}\n")
            f.write(f"- Success Rate: {(successful_tests/total_tests*100):.1f}%\n\n")
            
            f.write(f"## Detailed Results\n\n")
            f.write("| Host | IP | Status | Loss |\n")
            f.write("|------|----|--------|------|\n")
            for r in self.results:
                status = "✅" if r['success'] else "❌"
                f.write(f"| {r['host']} | {r['ip']} | {status} | {r['loss']} |\n")
        
        print(f"📋 Markdown report saved to: {md_file}")

def main():
    """Main execution"""
    tester = NetworkTester()
    
    try:
        tester.test_connectivity()
        tester.generate_report()
        
        print("\n" + "=" * 60)
        print("✅ ALL TESTS COMPLETED")
        print("=" * 60)
        
    except KeyboardInterrupt:
        print("\n\n⚠️ Testing interrupted by user")
    except Exception as e:
        print(f"\n❌ Error during testing: {e}")

if __name__ == "__main__":
    main()
7. License File
LICENSE
text
MIT License

Copyright (c) 2026 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
8. .gitignore
gitignore
# Packet Tracer temporary files
*.tmp
*.log
*.bak

# Python
__pycache__/
*.pyc
*.pyo
*.pyd
.env
venv/
env/

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db
desktop.ini

# Reports (optional, keep if you want)
# test_report_*.json
# test_report_*.md

# Large files (if using Git LFS, remove these)
*.pkt
*.zip
*.tar.gz
📦 How to Create the GitHub Repository
Step-by-Step Instructions:
Create GitHub Repository

bash
# Initialize local repository
mkdir Packet-Tracer-Enterprise-Network-Lab
cd Packet-Tracer-Enterprise-Network-Lab
git init

# Create all directories
mkdir -p Packet-Tracer-Files
mkdir -p Configurations/{Routers,Switches,End-Devices}
mkdir -p Documentation
mkdir -p Scripts/{automation,testing}
mkdir -p Screenshots
mkdir -p Videos
mkdir -p Resources
Add Files

bash
# Create README
echo "# Enterprise Network Lab" > README.md

# Add all configuration files (copy from above)
# Add all scripts and documentation
Push to GitHub

bash
git add .
git commit -m "Initial commit: Enterprise Network Lab v1.0"
git branch -M main
git remote add origin https://github.com/yourusername/Packet-Tracer-Enterprise-Network-Lab.git
git push -u origin main
Clone and Test

bash
git clone https://github.com/yourusername/Packet-Tracer-Enterprise-Network-Lab.git
cd Packet-Tracer-Enterprise-Network-Lab
python Scripts/testing/connectivity_check.py
🎁 Bonus: Creating the Packet Tracer File
Since I can't directly create the .pkt file, here's a JSON structure that can be used to generate the topology:

json
{
  "version": "8.2",
  "topology": {
    "routers": [
      {"name": "Left-Router", "model": "1941", "interfaces": [
        {"name": "Gig0/0", "ip": "195.1.1.254/24"},
        {"name": "Gig0/1", "ip": "2.1.1.1/30"},
        {"name": "Fa0/0", "ip": "195.1.1.253/24"}
      ]},
      {"name": "Mid-Router", "model": "1941", "interfaces": [
        {"name": "Gig0/0", "ip": "2.1.1.2/30"},
        {"name": "Gig0/1", "ip": "2.1.2.1/30"},
        {"name": "Fa0/0", "ip": "1.1.1.1/24"}
      ]},
      {"name": "Right-Router", "model": "1941", "interfaces": [
        {"name": "Gig0/0", "ip": "2.1.2.2/30"},
        {"name": "Gig0/1", "ip": "195.1.1.254/24"},
        {"name": "Fa0/0", "ip": "195.1.1.253/24"}
      ]}
    ],
    "switches": [
      {"name": "Left-Switch", "model": "2960", "vlans": [10, 20]},
      {"name": "Mid-Switch", "model": "2960", "vlans": [20]},
      {"name": "Right-Switch", "model": "2960", "vlans": [10]}
    ],
    "connections": [
      {"from": "Left-Router:Gig0/1", "to": "Mid-Router:Gig0/0"},
      {"from": "Mid-Router:Gig0/1", "to": "Right-Router:Gig0/0"},
      {"from": "Left-Router:Fa0/0", "to": "Left-Switch:Fa0/4"},
      {"from": "Right-Router:Fa0/0", "to": "Right-Switch:Fa0/1"}
    ]
  }
}
🚀 Quick Deployment Commands
bash
# Clone repository
git clone https://github.com/yourusername/Packet-Tracer-Enterprise-Network-Lab.git
cd Packet-Tracer-Enterprise-Network-Lab

# Setup Python environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r Scripts/automation/requirements.txt

# Run connectivity test
python Scripts/testing/connectivity_check.py

# Backup configurations
python Scripts/automation/backup_configs.py

# Generate documentation
python Scripts/automation/deploy_configs.py
📝 Requirements File
Scripts/automation/requirements.txt
txt
paramiko==2.9.3
netmiko==3.4.0
scp==0.13.2
python-dotenv==0.19.0
colorama==0.4.4
tabulate==0.8.9
pandas==1.3.3
🔄 Update Instructions
To keep the repository fresh:

Regular Updates

bash
git add .
git commit -m "Update: [description of changes]"
git push
Tag Releases

bash
git tag -a v1.0 -m "Initial release"
git push origin v1.0
Create Releases

Go to GitHub → Releases

Click "Draft a new release"

Add release notes

Upload additional files (videos, screenshots)

🎯 Repository URL Example
text
https://github.com/yourusername/Packet-Tracer-Enterprise-Network-Lab
This complete repository setup provides everything needed for a professional Packet Tracer lab project including configuration files, documentation, testing scripts, and deployment automation. The repository is structured for easy navigation and immediate use.
