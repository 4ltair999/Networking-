_____________
# Mind map networks/hacking
# 1. Fundamentals and Architecture

- ### Network Models: TCP/IP vs OSI.

<img width="970" height="572" alt="Captura de pantalla 2026-07-02 183036" src="https://github.com/user-attachments/assets/3cbbf64f-ca39-4c93-88bc-c2969f3d09c1" />

  - ### Encapsulation:

     **Encapsulation** is the process where raw data moves down through the **TCP/IP layers**, and each layer wraps the data inside a new container by adding its own tracking label, known as a **Header**.

 **The Technical Names & Labels (From Top to Bottom)**

As data drops through each layer, it changes its technical name (**PDU**) because of the specific "mark" or stamp left by that layer:

1. **Application Layer ➔ Data**
    
    - **The Mark:** The raw payload or protocol command (e.g., an HTTP GET request).
        
2. **Transport Layer ➔ SEGMENT / DATAGRAM - TCP / UDP)**
    
    - **The Mark:** Adds the **Source and Destination Ports** (defines _how_ it travels and _which_ service handles it).
    
3. **Internet Layer ➔ PACKET (IP)**
    
    - **The Mark:** Adds the **Source and Destination IP Addresses** (defines the logical sender and ultimate destination).
    
4. **Network Access Layer ➔ FRAME (Ethernet)**
    
    - **The Mark:** Adds the **Source and Destination MAC Addresses** (defines the physical hardware devices handling the transmission locally).
    
5. **Physical Layer ➔ BITS**
    
    - **The Mark:** Converts the entire wrapped package into **1s and 0s** to be pushed over the wire or through the air.

<img width="1174" height="651" alt="Captura de pantalla 2026-07-02 183239" src="https://github.com/user-attachments/assets/a07f3351-51ad-41e4-8cdf-b71cc9a351ea" />

- ### Network Types:

    - LAN (Local Area Network)
    
    - WAN (Wide Area Network)
    
    - MAN (Metropolitan Area Network) -> Between LAN and WAN
    
    - PAN (Personal Area Network)
    
    - VPN (Virtual Private Network)

- ### Network Topologies (How devices are organized and connected):

- ***Bus (Simplest and most dangerous)***

     - **What it is:** All devices are connected to a single, central cable (the "bus"). Information travels down this backbone, and every node can see it.
    
    - **Why it is dangerous:** If the central cable breaks or is cut at any point, the entire network goes down instantly. Additionally, because everyone shares the same physical wire, intercepting other users' traffic is extremely easy.

```
    [PC]      [PC]      [PC]
      |         |         |
================================= (Central Backbone Cable)
      |         |         |
     [PC]      [PC]      [PC]
```

- **Star**

     - **What it is:** Every device connects independently to a central, single point (such as a Switch or a Hub).
    
    - **Why it matters:** This is the most common topology today. If one computer's cable damages, only that specific computer loses connection; the rest of the network keeps working perfectly. The central node is the only single point of failure.

```
        [PC]   [PC]
          \     /  
     [PC]--[Switch]--[PC]
          /     \  
        [PC]   [PC]
```

- **Ring**

     - **What it is:** Devices are connected one after another, forming a closed loop or circle. Data travels in a single direction from one machine to the next until it reaches its destination.
    
    - **Why it matters:** If a single computer turns off, disconnects, or crashes, the ring breaks, and the entire network stops transmitting data.

```
       [PC] —— [PC]
      /            \
    [PC]          [PC]
      \            /
       [PC] —— [PC]
```

- **Mesh**

     - **What it is:** Every device is connected directly to every other device (Full Mesh) or has multiple redundant paths between nodes (Partial Mesh). There is no single central intermediary.
    
    - **Why it matters:** It provides the highest redundancy and fault tolerance. If one path or node goes down, traffic simply takes an alternative route. It is expensive to cable but highly reliable.

```
       [PC] —————— [PC]
      /   \        /   \
     /     \      /     \
    /       \    /       \
 [PC]——————— [PC] ——————— [PC]
```

- **Tree**

     - **What it is:** A combination of star topologies arranged in a hierarchy. There is a "root" central node connected to multiple secondary switches, which in turn connect to the end-user computers.
    
    - **Why it matters:** It allows the network to expand in an organized way by departments, floors, or sections. If a secondary switch fails, only the specific branch depending on it goes offline, protecting the rest of the tree's structure.

```
               [Root Switch]
                /         \
        [Switch 1]       [Switch 2]
         /      \          /      \
     [PC 1]   [PC 2]   [PC 3]   [PC 4]
```

- **Physical Components:**
    
    - **Switch**
  
         - **What it does:** A "smart" device. It uses an internal **MAC Address Table** to map devices to physical ports, forwarding data **only** to the specific destination port.
        - **Security impact:** Secure by design. Traffic is isolated between the sender and receiver, preventing other devices on the network from spying on the conversation.

    - **Hub**

         - **What it does:** A "dumb" device that lacks intelligence. When it receives data on one port, it blindly copies (**broadcasts**) it to **every single port**.
        - **Security impact:** Highly insecure. Any connected device can use a packet sniffer (like Wireshark) to capture and read everyone else's traffic.
# 2. Addressing

- **MAC (Media Access Control):** Physical identifier of the hardware.

     A MAC address consists of **12 hexadecimal characters** (0-9, A-F) grouped in pairs, usually separated by colons or hyphens:

```
00:1A:2B:3C:4D:5E
```

```
               00 : 1A : 2B  :  3C : 4D : 5E
              └────────────┘   └────────────┘
                    │                │
              First 3 Bytes    Last 3 Bytes
               (24 bits)        (24 bits)
                    │                │
        ┌───────────┴───────────┐ ┌──┴────────────────────┐
        │          OUI          │ │          NIC          │
        │ (Organization Unique  │ │  (Network Interface   │
        │      Identifier)      │ │    Controller ID)     │
        │                       │ │                       │
        │ Vendor/Manufacturer ID│ │ Unique Serial Number  │
        │  (e.g., Intel, Asus)  │ │  assigned by factory  │
        └───────────────────────┘ └───────────────────────┘
```

- **IP Addresses:**
    
    - IPv4 (RFC 1918 private ranges)

         An IPv4 address is **32 bits** long, written in **dotted-decimal notation** (four numbers from 0 to 255 separated by periods, e.g., `192.168.1.1`).
         
         ***IPv4 addresses are running out***

    - IPv6

     An IPv6 address is **128 bits** long, written in **hexadecimal** and separated by colons. It was created to provide a virtually infinite pool of IP addresses.

     A typical IPv6 address looks like this: 
     
```
 2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

It is split perfectly into two halves:

- **First 64 bits (Global Routing Prefix + Subnet ID):** Network Identifier (how routers find the network).
    
- **Last 64 bits (Interface ID):** Host Identifier (the specific device, often derived directly from the hardware's MAC address).



- **Segmentation and Resizing:**
    
    - Subnetting:**Subnetting** is the practice of splitting a single, large network into smaller, isolated sub-networks (called **subnets**).
    
     Instead of having thousands of devices in one massive room shouting at each other (causing traffic jams and security risks), subnetting builds walls to create organized, smaller departments.
     
    - Network masks: A **Network Mask** (or Subnet Mask) is a 32-bit sequence used by computers to determine which part of an IP address belongs to the **Network** (the neighborhood) and which part belongs to the **Host** (the specific house).
        
    - CIDR: **CIDR** (Classless Inter-Domain Routing) is the modern method used to write and allocate IP addresses. It replaced the old, rigid "Class" system (Class A, B, C) which wasted millions of IPs.
     
     Instead of writing a full, bulky network mask like `255.255.255.0`, CIDR uses a **forward slash (`/`) followed by a number** right after the IP.

```
Subnet Mask:   255      .  255      .  255      .  0
Binary:        11111111 .  11111111 .  11111111 .  00000000
               └─────────────────┬────────────────┘
                        Count them: 24 Ones

CIDR Notation: /24
```

- **MTU (Maximum Transmission Unit):** Maximum packet size restriction.
    
- **Traffic Distribution Patterns:**
    
    - **Unicast:** One-to-one communication. Data is sent from a single source directly to a single, specific destination device using its unique IP address.
        
    - **Broadcast:** One-to-all communication. Data is sent from a single source to every single device connected within the local network segment or subnet simultaneously.
        
    - **Multicast:** One-to-many communication. Data is sent from a single source to a specific, closed group of interested devices that have joined a designated multicast group address.
        
    - **Loopback:** Self-communication. A virtual network interface (typically `127.0.0.1` in IPv4) used by a device to send network traffic back to itself for local software testing and diagnostic purposes.
        
    - **Anycast:** One-to-the-closest communication. Data is sent to a single IP address shared by multiple physical servers, and the network automatically routes the packet to the geographically or topologically nearest server.
        
    - **Geocast:** One-to-geographic-area communication. Data is delivered exclusively to a group of target destinations located within a specific, predefined geographical boundary or zone.
        
    - **Peer to Peer (P2P):** Decentralized communication architecture where every device (peer) on the network acts as both a client and a server, sharing resources directly with other peers without a central server.
        
    - **Point to Multipoint (P2MP):** A specific communication architecture where a single central location or device establishes distinct, direct communication paths to multiple specific, registered destination devices.
# 3. Protocols (Structure under TCP/IP Model)

### A. Application Layer

Processes the content, software requests and high-level encryption.

- **HTTP / HTTPS (port 80/443):** Web browsing in clear text and secure.
    
- **DNS (port 53):** Translation of domain names to IP addresses.
    
- **TLS:** Encryption protocol to secure communications (used by HTTPS).
    
- **DHCP (port 67):** Automatic and dynamic assignment of IP addresses in the network.
    
- **SMB (Server Message Block) (port 445):**
    
    - SMB is in Application Layer (Layer 7) protocol that was invented so that computers on the same local network can share files, folders and printers with each other. It is the system that Windows uses by default when you enter the file explorer and see the shared folders of another machine on the local network.
        
        **Why a hacker cares about it:** Historically, SMB has been one of the protocols with the most destructive security flaws. Famous vulnerabilities like EternalBlue (which triggered the WannaCry ransomware) abused flaws in this protocol to take full control of servers without the need for passwords. Furthermore, it is common for network administrators to leave shared folders misconfigured (with read permissions for anyone), which allows an attacker to steal internal documents or find passwords in text files.
        
- **SNMP (Simple Network Management Protocol) (port 161/162):**
    
    - SNMP is another Application Layer (Layer 7) protocol, but its purpose is the administration and monitoring of devices. It is used by IT administrators to centrally monitor the health of routers, switches, servers and firewalls across the company (for example, to know how much RAM memory they are using or if a network cable disconnected).
        
    - To answer the administrator's questions, devices store their information in an internal database called MIB. To access it, a key called "Community String" is required.
        
        **Why a hacker cares about it:** In many networks, administrators leave the default key that comes from the factory (the most common default key is, literally, the word public). If an attacker discovers that key, they can interrogate the SNMP protocol to give them a perfect inventory of the company: usernames, what operating systems they use, what other devices are connected to the network and how the internal infrastructure is structured.
        

### B. Transport Layer

Manages the logic of how data travels (channels, flow control and connection).

- **TCP:** Connection-oriented, reliable and with error control.

- **UDP:** Non-connection-oriented, fast and without delivery confirmation.

- **LDAP/S (port 389/636):** LDAP is an Application Layer protocol used to centralize and manage user credentials, permissions, and corporate resources in a hierarchical directory database. It acts as a central corporate phonebook for user authentication. LDAPS is the secure version of this protocol, which encrypts the transmission using TLS to prevent credential sniffing on the wire.

     In internal penetration testing and Active Directory environments, LDAP is a massive goldmine. A single successful query against the LDAP service can expose the entire corporate infrastructure, dumping complete lists of usernames, emails, computer objects, group policies, and high-value targets like Domain Administrators. It is also actively audited to find structural misconfigurations, such as service account passwords accidentally stored in description fields.

### C. Internet Layer

It is responsible for defining logical routes, IP addressing and control messages.

- **ICMP (not port assigned):** Diagnostic and control messages (used by diagnostic commands).

### D. Network Access Layer (Link / Physical)

Handles physical addressing (MAC) and local delivery of data in the same network segment.

- **ARP (Address Resolution Protocol) (not port assigned):**
    
    - It is used when we need to send data from one device to another but we only know the IP of the other and not its MAC. ARP asks with a broadcast who owns that IP so that it sends a signal.
        
    - There are ARP tables hosted on each system for the identification of IPs without MAC.
        
    - It allows spoofing because it does not have authentication methods, which makes it more vulnerable.
        

# 4. Traffic Analysis

- **Wireshark:** 

    - **Key Characterization:** A graphical (GUI) network protocol analyzer. It allows you to capture and interactively browse network traffic in real-time with full visual depth, using color-coded rows and clickable dropdowns to dissect every single layer of a packet.
    - **Best used for:** Deep, visual analysis, debugging complex protocols, and following full TCP streams or conversations comfortably on a desktop interface.

- **Tcpdump:**

     - **Key Characterization:** A command-line (CLI) data-network packet analyzer. It has no graphical interface and outputs raw text directly to the terminal or saves it straight into a `.pcap` file, running with minimal system resource consumption.
    
     - **Best used for:** Quick troubleshooting on remote servers, headless Linux environments via SSH, or automated scripts where running a heavy graphical interface is impossible or inefficient.
# 5. Reconnaissance and Enumeration

- **osint-y-whois:** External public information (Outside the network).
    
- **host-discovery:** Discovering which hosts are alive (ping sweeps, arp-scan).
    
- **port-scanning:** Port scanning and service detection (nmap).
    
- **banner-grabbing:** Identifying exact software versions.
    
- **servicios-infraestructura:** SMB, SNMP, LDAP (Deep enumeration).
    
- **dns-zone-transfer:** Massive data extraction from the DNS server.
    
- **Traceroute**
    
- **Dig**
