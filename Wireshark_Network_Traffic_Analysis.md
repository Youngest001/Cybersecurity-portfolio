# Wireshark Network Traffic Analysis

## Introduction

This practical exercise involved analysing a network packet capture file (`wireshark_practice.pcap`) using Wireshark. The objective was to investigate network communication, identify protocols, examine login credentials, detect port scanning activities and identify suspicious external connections.

## Question 1: How many packets, and how long does the capture cover?

**Answer:**

- Total packets captured: 70
- Capture duration: 18 hours, 12 minutes.
- First packet: 25 November 2026, 10:00:00
- Last packet: 26 November 2026, 04:12:00

## Question 2: Find the ARP exchange. Who asked, and who answered? Which MAC does 192.168.56.1 have?

**Answer:**

The computer with IP address `192.168.56.10` sent an ARP request asking for the MAC address of `192.168.56.1`.

The computer with IP address `192.168.56.1` responded with its MAC address.

- Requester IP: `192.168.56.10`
- Responder IP: `192.168.56.1`
- Responder MAC address: `52:54:00:12:35:01`

## Question 3: Find the ping. How many requests and replies?

**Answer:**

The ICMP capture contained 4 packets:

- Echo Requests: 2
- Echo Replies: 2

The computer `192.168.56.10` sent two ping requests to `192.168.56.1`, which successfully responded to both requests.

## Question 4: Find the DNS lookup. What name, and what IP came back?

**Answer:**

The DNS query requested the IP address of `shop.example.test`.

The DNS server returned `192.168.56.20` as the answer (A record).

- Requested domain: `shop.example.test`
- Requesting computer: `192.168.56.10`
- DNS server: `192.168.56.1`
- Returned IP address: `192.168.56.20`

## Question 5: Find the login. Use http.request.method == "POST", then Follow TCP Stream. What username and password were sent?

**Answer:**

An HTTP POST request was identified using the filter:

`http.request.method == "POST"`

The TCP stream revealed the following login credentials:

- Username: `ada`

**Security observation:** The credentials were transmitted over unencrypted HTTP, making them readable to anyone able to capture the traffic.

## Question 6: For the machine that touched many ports on 192.168.56.20, find which machine, which ports, and which were open. List the open and closed ports along with their services.

**Answer:**

The machine that scanned multiple ports on `192.168.56.20` was identified as:

- Scanning machine: `192.168.56.66`
- Target machine: `192.168.56.20`

### Open Ports

| Port | Service |
|---|---|
| 22 | SSH (Secure Shell) |
| 80 | HTTP (Hypertext Transfer Protocol) |

### Closed Ports

| Port | Service |
|---|---|
| 21 | FTP (File Transfer Protocol) |
| 23 | Telnet |
| 25 | SMTP (Simple Mail Transfer Protocol) |
| 110 | POP3 (Post Office Protocol) |
| 135 | Microsoft RPC |
| 139 | NetBIOS Session Service |
| 443 | HTTPS |
| 445 | SMB (Server Message Block) |
| 3389 | RDP (Remote Desktop Protocol) |

**Analysis:** SYN-ACK responses were used to identify open ports, while RST-ACK responses were used to identify closed ports.

## Question 7: Later, 192.168.56.20 sent data to an outside address. Which address and port, how many bytes and at what time?

**Answer:**

The TCP Conversations analysis identified communication between the internal machine and an external address.

- Internal IP address: `192.168.56.20`
- External IP address: `203.0.113.99`
- Destination port: `4444`
- Data transferred: Approximately `44 kB` according to the TCP Conversations statistics.
- Actual application data payload: `42,000 bytes`
- Connection started: 26 November 2026, 04:12:00
- First data transmission: 04:12:00.100
- Connection duration: Approximately `0.390 seconds`

This communication was suspicious and required further investigation.

## Question 8: What finding is the most serious and what do you do next?

**Answer:**

The most serious finding was the suspicious outbound communication between `192.168.56.20` and the external IP address `203.0.113.99` through port `4444`, involving approximately 44 kB of data.

Another serious finding was the transmission of login credentials over unencrypted HTTP.

### Recommended Actions

1. Investigate the external IP address and determine whether the connection is legitimate.
2. Identify the application or process responsible for the outbound connection.
3. Scan the affected machine for malware or unauthorized software.
4. Block the suspicious connection if it is confirmed to be malicious.
5. Change the exposed login credentials.
6. Enforce HTTPS to protect login information during transmission.
7. Preserve network logs and other evidence for further investigation.

## Conclusion

The Wireshark analysis helped identify network communication, ARP activity, ICMP traffic, DNS queries, HTTP login credentials, port scanning activities and suspicious external communication.

The exercise demonstrated the importance of network traffic monitoring, identifying suspicious activities and applying appropriate security measures to protect computer systems.
