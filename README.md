# University Information and Communication System (Network Security Focus)

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue)
![Networking](https://img.shields.io/badge/Networking-OSPF-green)
![Security](https://img.shields.io/badge/Network%20Security-VLAN%20%7C%20VPN%20%7C%20Firewall-red)

This project represents a **University Information and Communication System** designed and implemented in **Cisco Packet Tracer**, with a strong focus on **network architecture and security**.

The system is built using a **three-layer hierarchical network model** (Core, Distribution, Access) and simulates a real-world university campus network with multiple faculties, services, and security mechanisms.

---

## Network Architecture

- **Network Model:** 3-layer hierarchical model  
  - Core Layer  
  - Distribution Layer  
  - Access Layer  

- **Routing Protocol:** OSPF (Open Shortest Path First)

- **Cloud Infrastructure:**
  - Public Cloud
  - Private Cloud

Both clouds are implemented using dedicated servers providing essential network services.

---

## Implemented Servers and Services

- Web Server  
- Mail Server  
- FTP Server  
- DNS Server  
- DHCP Server  
- Syslog Server  
- AAA Server  

These services are distributed across public and private cloud environments to simulate enterprise-level infrastructure.

---

## Campus Network Structure

The university network consists of:

- **13 faculty networks**, each divided into:
  - Professor network
  - Student network

- **Wireless Networks:**
  - Secure WLAN using **WPA2-PSK**
  - Open (unsecured) WLAN for students and guest professors who require fast access without authentication

- Additional dedicated networks:
  - University Library
  - Student Dormitory
  - Script Office
  - Main University Building, divided into:
    - IT Department
    - Legal Department
    - Administration
    - Finance Department

---

## Implemented Security Mechanisms

The project includes multiple **Layer 2 and Layer 3 security mechanisms**, commonly used in enterprise networks:

- VLAN segmentation
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- BPDU Guard
- Access Control Lists (ACL)
- Network Address Translation (NAT)
- Firewall configuration
- Site-to-Site IPsec VPN tunnel between cloud environments

These mechanisms ensure network segmentation, traffic control, protection against spoofing attacks, and secure inter-site communication.

---

## Project Goals

- Design a scalable and secure campus network
- Apply real-world networking and security concepts
- Simulate enterprise-level infrastructure using Cisco Packet Tracer
- Demonstrate understanding of routing, segmentation, and security best practices

---

## Tools & Technologies

- Cisco Packet Tracer
- OSPF Routing Protocol
- IPsec VPN
- VLAN & Switching Technologies
- Network Security Mechanisms (Layer 2 & Layer 3)

---

##  How to Open the Project

1. Install **Cisco Packet Tracer**
2. Open the `.pkt` file included in this repository
3. Explore the topology, device configurations, and security mechanisms

---

## Author

**Ada**  
Bachelor of Electrical Engineering  
Focus: Telecommunications, Networking, and Network Security  

🔗 GitHub: https://github.com/a9t9Ada  
🔗 LinkedIn: https://www.linkedin.com/in/adelina-tufekcic-3325b8373  

---

##  License

This project is licensed under the MIT License – see the `LICENSE` file for details.
