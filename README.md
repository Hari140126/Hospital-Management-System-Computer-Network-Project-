# Hospital Management System (Computer Networks Project)

This project demonstrates the design and simulation of a **Hospital Management System Network** using **Cisco Packet Tracer**.  
The network interconnects multiple hospital departments such as **Reception, Pharmacy, Ward Section, Administration,** and the **Server Room**, enabling secure, centralized, and efficient data communication.

---

## 📌 Project Objective
The main objective of this project is to create a **structured, scalable, and secure hospital network** that allows real-time data exchange between departments.  
The network ensures:
- Reliable communication between hospital units
- Easy access to centralized patient and staff data
- Reduced delays in hospital operations
- Improved coordination and data accuracy

---

## 🏥 Hospital Network Departments
| Department | Purpose |
|----------|---------|
| Reception | Patient entry, appointments, registration |
| Pharmacy | Prescription verification, medicine issue |
| Ward Section | Patient monitoring, nurse & doctor systems |
| Administration | Billing, HR, hospital records |
| Server Room | DNS, Web, and Database services |

---

## 🧱 Network Design Overview
- **Topology Used:** Hierarchical Star Topology  
- **Core Device:** Central Router  
- **Each Department:** Own Switch + Multiple PCs  
- **Server Room:** Web Server, DNS Server, Database Server  
- **Communication:** Inter-VLAN / Subnet Routing via Router  

This design helps maintain **security**, **scalability**, and **organized network traffic**.

---

## 🌐 IP Addressing Plan

| Department | Network | Subnet Mask | Gateway | Approx Devices |
|-----------|---------|-------------|---------|----------------|
| Reception        | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | 10 PCs |
| Pharmacy         | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | 8 PCs |
| Ward Section     | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | 12 PCs |
| Administration   | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | 6 PCs |
| Server Room      | 192.168.50.0/24 | 255.255.255.0 | 192.168.50.1 | DNS, Web, DB Servers |

- **Static IPs:** Router, Servers  
- **Dynamic IPs:** PC users (via DHCP)

---

## ⚙️ Working & Configuration Steps
1. Devices are placed and connected (Router → Switches → PCs).
2. IP addresses are assigned based on the subnet plan.
3. Router interfaces are configured to enable inter-department routing.
4. DNS, Web, and Database servers are configured in the Server Room.
5. Connectivity is verified using:
   - `ping` command
   - Accessing Web Server through browser

---

## 🖥️ Output Verification
- Successful communication between all departments
- Hospital portal accessible from all PCs
- DNS name resolution working correctly
- No packet loss during inter-department communication

---

## ✅ Result
The Hospital Management System Network was successfully designed, simulated, and verified.  
It demonstrates:
- **Centralized hospital data access**
- **Secure inter-department communication**
- **Efficient and scalable network architecture**

---

## 📚 References
- Cisco Networking Academy — Packet Tracer
- TutorialsPoint — Computer Networks Basics
- GeeksforGeeks — Subnetting & Routing
