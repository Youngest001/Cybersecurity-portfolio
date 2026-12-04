# Extended Access Control List (ACL) Practical

## Objective
To configure an Extended Access Control List (ACL) on a Cisco router to prevent PC3 from accessing LAN A while allowing other network traffic.

## Network Topology
The network consists of:
- LAN A: PC1 and PC2
- LAN B: PC3 and PC4
- Cisco 2911 Router
- Two Cisco 2960 switches

## IP Addressing

| Device | IP Address |
|---|---|
| PC3 | 192.168.2.10 |
| PC1 | 192.168.1.10 |
| Router LAN A | 192.168.1.1 |
| Router LAN B | 192.168.2.1 |

## ACL Configuration

The following commands were entered on Router1:

```cisco
enable
configure terminal
access-list 100 deny ip host 192.168.2.10 192.168.1.0 0.0.0.255
access-list 100 permit ip any any
interface gigabitEthernet0/1
ip access-group 100 out
end
```

## Testing and Verification

**1. PC3 Connectivity Test**

PC3 attempted to ping PC1 (192.168.1.10). The connection was blocked.

![PC3 Blocked Test](screenshots/PC3_Blocked_Test.png)

**2. ACL Verification**

The `show access-lists` command confirmed that the deny rule had 4 matches.

![ACL Verification](screenshots/ACL_Verification.png)

**3. PC4 Connectivity Test**

PC4 successfully communicated with PC1, confirming that other traffic was permitted.

![PC4 Successful Test](screenshots/PC4_Successful_Test.png)

## Conclusion

I successfully configured an Extended ACL on a Cisco 2911 router.

The configuration prevented PC3 (192.168.2.10) from accessing LAN A (192.168.1.0/24), while allowing PC4 and other permitted traffic to communicate with LAN A.

This practical helped me understand how Extended Access Control Lists control network traffic using source and destination IP addresses.

## ACL Configuration

The Extended ACL (Access Control List) was configured on the Cisco 2911 router to prevent PC3 from accessing LAN A.

```bash
access-list 100 deny ip host 192.168.2.10 192.168.1.0 0.0.0.255
access-list 100 permit ip any any
```

## Testing and Verification

The ping test was performed from PC4 to PC1 (192.168.1.10).

The ping was successful, confirming network connectivity for permitted traffic.

## Screenshots

### 1. ACL Configuration
![ACL Configuration](screenshots/ACL_Configuration.png)

### 2. Ping Test
![Ping Test](screenshots/Ping_Test.png)

## Conclusion

This practical demonstrated how Extended ACLs can control network traffic by filtering packets based on source and destination IP addresses.
