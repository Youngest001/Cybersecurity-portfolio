# Day 7: Networking Fundamentals

## 1. TCP/IP Model and Its Layers

The TCP/IP model (Transmission Control Protocol/Internet Protocol) is a networking model that explains how devices communicate and exchange data over the internet and other networks.

It consists of four layers:

**1. Application Layer**
- Provides network services to applications.
- Allows users to access services such as websites, email and file transfers.
- Protocols: HTTP, HTTPS, FTP, DNS, SMTP.

**2. Transport Layer**
- Responsible for communication between devices.
- Controls data delivery, reliability and error recovery.
- Protocols: TCP and UDP.
- Data Unit: Segment (TCP) or Datagram (UDP).

**3. Internet Layer**
- Responsible for logical addressing and routing data between networks.
- Uses IP addresses to identify devices and determine where data should go.
- Protocols: IP, ICMP.
- Data Unit: Packet.

**4. Network Access Layer**
- Handles communication between devices on the same physical or local network.
- Deals with MAC addresses and transmission over network media.
- Technologies: Ethernet and Wi-Fi.
- Data Unit: Frame.

### Difference Between TCP/IP Model and OSI Model

The OSI model has seven layers, while the TCP/IP model has four layers.

| OSI Model | TCP/IP Model |
|---|---|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |

**Key Differences:**
- OSI has seven layers, while TCP/IP has four layers.
- OSI is mainly a reference model used to understand network communication.
- TCP/IP is a practical protocol suite used for real-world network communication.
- TCP/IP combines some functions that are separated in the OSI model.

## 2. Data Units in the OSI Model and Encapsulation

A data unit is the amount or form of data handled at a particular layer of a network model.

The data units in the OSI model are:

1. Application Layer – Data
2. Presentation Layer – Data
3. Session Layer – Data
4. Transport Layer – Segment
5. Network Layer – Packet
6. Data Link Layer – Frame
7. Physical Layer – Bits

### What Is Encapsulation?

Encapsulation is the process of adding protocol information (headers and sometimes trailers) to data as it moves down the layers of a network model before transmission.

### How Encapsulation Works

1. Application Layer: Creates the original data.
2. Presentation Layer: Formats or encrypts the data when required.
3. Session Layer: Manages communication sessions.
4. Transport Layer: Adds a transport header, forming a segment.
5. Network Layer: Adds an IP header, forming a packet.
6. Data Link Layer: Adds a frame header and trailer, forming a frame.
7. Physical Layer: Converts the frame into bits for transmission.

### Decapsulation

Decapsulation is the reverse process. It occurs when the receiving device removes the added headers and trailers as data moves up the OSI layers until the original data reaches the application.

**Importance of Encapsulation:**
- Helps devices communicate across networks.
- Provides addressing information.
- Supports reliable data transmission.
- Helps identify the protocols used during communication.

## 3. Network Ports and Common Ports

A port is a logical communication endpoint used by network applications and services.

Ports help a computer identify which application or service should receive incoming network traffic.

Port numbers range from 0 to 65535.

### Common Network Ports

| Port | Protocol/Service | Purpose |
|---|---|---|
| 20 | FTP | File transfer data |
| 21 | FTP | File transfer control |
| 22 | SSH | Secure remote access |
| 23 | Telnet | Unencrypted remote access |
| 25 | SMTP | Sending emails |
| 53 | DNS | Domain name resolution |
| 67 | DHCP | DHCP server |
| 68 | DHCP | DHCP client |
| 80 | HTTP | Web communication |
| 110 | POP3 | Receiving emails |
| 143 | IMAP | Email retrieval |
| 443 | HTTPS | Secure web communication |
| 3389 | RDP | Remote Desktop access |

### Categories of Port Numbers

**1. Well-Known Ports (0–1023)**

These ports are assigned to common services and protocols.

**2. Registered Ports (1024–49151)**

These ports are registered for specific applications and services.

**3. Dynamic or Private Ports (49152–65535)**

These ports are commonly used temporarily by client applications during network communication.

### Why Are Ports Important in Cybersecurity?

- They help identify running network services.
- They allow firewalls to control network traffic.
- Open ports can expose services to attackers if not properly secured.
- Security analysts use port scanning to identify exposed services.
- Closing unnecessary ports helps reduce the attack surface.

## Conclusion

Understanding the TCP/IP model, OSI data units, encapsulation and network ports is important in networking and cybersecurity.

These concepts help explain how information travels across networks, how devices communicate and how security professionals identify and protect network services.

