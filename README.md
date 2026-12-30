# Project R16 – Secure Enterprise Network Documentation

Prepared by: Mohamed Mahmoud Ali Hamed · Cisco Packet Tracer 9.0

## 1. Introduction

Project R16 is a multi-site enterprise network that applies a different security technology in each zone, with all zones connected by authenticated OSPF. This document is based on the saved device configurations. Screenshots and command outputs are to be captured from the running simulation.

**Objectives**

- Provide end-to-end routing between all sites using OSPF with MD5 authentication.

- Harden device management with SSH, hashed secrets, AAA and role-based CLI views.

- Protect the access layer against Layer 2 attacks.

- Filter and inspect traffic with ACLs, a zone-based firewall, an ASA firewall and an IOS IPS.

- Encrypt traffic between two sites using a site-to-site IPsec VPN.

## 2. Network Topology

![](media/image1.png)

**full topology from the Logical workspace**

The backbone is formed by R8, R9, R10 and R12, which provide redundant paths.

| Device           | Model      | Role                                        |
|------------------|------------|---------------------------------------------|
| R1               | ISR4321    | Role-based CLI views                        |
| R2, R11          | ISR4321    | IPsec VPN peers                             |
| R3               | ISR4321    | AAA client, server LAN gateway              |
| R4               | ISR4321    | IOS IPS                                     |
| R5               | ISR4321    | Inter-VLAN routing and DHCP                 |
| R6               | ISR4321    | Zone-based firewall                         |
| R7               | ISR4321    | IPv4 ACLs, dual-stack LAN                   |
| R8, R9, R10, R12 | ISR4321    | Backbone                                    |
| ASA0             | ASA 5506-X | Firewall with inside, DMZ and outside       |
| Switches         | 2960-24TT  | Access layer; S1, S2 and S6 carry the VLANs |

## 3. IP Addressing Plan

All addresses are subnetted from 10.10.10.0/24 using VLSM.

### 3.1 LANs

| Network                     | Gateway | Hosts                                               |
|-----------------------------|---------|-----------------------------------------------------|
| 10.10.10.0/29               | R2 .1   | PC1 .3, switch .2                                   |
| 10.10.10.8/29               | R3 .9   | TACACS+ .10, RADIUS .11, Syslog/NTP .12, switch .13 |
| 10.10.10.16/29 (VLAN 99)    | R5 .17  | S2 .18, S1 .19                                      |
| 10.10.10.24/29              | R1 .25  | PC0 .26, switch .27                                 |
| 10.10.10.32/29              | R11 .33 | PC11 .34, switch .35                                |
| 10.10.10.40/29 (ASA DMZ)    | ASA .41 | Server0 .42, switch .43                             |
| 10.10.10.48/29 (ASA inside) | ASA .49 | switch .50, PC12 .51                                |
| 10.10.10.56/29 (R6 DMZ)     | R6 .57  | Web/DNS .58, switch .59                             |
| 10.10.10.128/29 (VLAN 10)   | R5 .129 | PC3 (DHCP)                                          |
| 10.10.10.136/29 (VLAN 20)   | R5 .137 | PC4 (DHCP)                                          |
| 10.10.10.144/28             | R7 .145 | S9 .146, PC6–PC10 .147–.151                         |
| 10.10.10.160/29             | R6 .161 | PC5 .163                                            |
| 10.10.10.168/29             | R4 .169 | switch .170, PC2 .171                               |
| 2001:DB8:10:7::/64          | R7 ::1  | PC6–PC10 ::6–::10                                   |

### 3.2 Point-to-point links (/30)

| Link      | First address | Second address |
|-----------|---------------|----------------|
| R10 – R1  | R10 .65       | R1 .66         |
| R10 – R2  | R10 .69       | R2 .70         |
| R10 – R12 | R10 .73       | R12 .74        |
| R10 – R9  | R10 .77       | R9 .78         |
| R12 – R11 | R12 .81       | R11 .82        |
| R12 – R8  | R12 .85       | R8 .86         |
| R9 – R8   | R9 .89        | R8 .90         |
| R9 – R3   | R9 .93        | R3 .94         |
| R9 – R4   | R9 .97        | R4 .98         |
| R9 – ASA0 | R9 .101       | ASA .102       |
| R9 – R5   | R9 .105       | R5 .106        |
| R8 – R6   | R8 .109       | R6 .110        |
| R8 – R7   | R8 .113       | R7 .114        |

## 4. Routing: OSPF

OSPF is a link-state protocol that computes shortest paths with the Dijkstra algorithm. All routers and the ASA run process 1 in area 0 with MD5 authentication. R5 uses passive interfaces on its VLAN sub-interfaces.

```
router ospf 1
 router-id 9.9.9.9
 area 0 authentication message-digest
 network 10.10.10.0 0.0.0.255 area 0
interface Serial0/1/0
 ip ospf message-digest-key 1 md5 <key>
```

**Verification:** show ip ospf neighbor should show neighbors in FULL state. show ip route ospf should list the remote subnets.

![](media/image2.png)

**show ip ospf neighbor on R9**

![](media/image3.png)

**show ip route on R9**

## 5. Layer 2 Security (R5, S1, S2, S6)

| Feature                 | Configuration                         | Protects against              |
|-------------------------|---------------------------------------|-------------------------------|
| VLANs 10, 20, 99        | 802.1Q trunks, native VLAN 99         | Flat broadcast domain         |
| STP priorities          | S2 root (24576), S1 secondary (28672) | Loops, unpredictable root     |
| Root Guard              | S2 trunk ports to S1 and S6           | Rogue root bridge             |
| PortFast and BPDU Guard | Access ports                          | Unauthorized switches         |
| Port Security           | Maximum 2, sticky, restrict           | MAC flooding, unknown devices |
| DHCP Snooping           | VLANs 10, 20; rate limit 5            | Rogue DHCP, starvation        |
| Dynamic ARP Inspection  | VLANs 10, 20                          | ARP spoofing                  |
| Unused ports            | VLAN 1000, shutdown                   | Unused access points          |
| Nonegotiate             | Trunk ports                           | DTP-based VLAN hopping        |

R5 routes between VLANs (router-on-a-stick) and serves DHCP pools VLAN10_POOL and VLAN20_POOL.

**Verification:** ipconfig /renew on PC3 and PC4 should return an address from the matching VLAN. show ip dhcp snooping binding should list both.

![](media/image4.png)

**PC3 and PC4 DHCP addresses**

![](media/image5.png)

**show ip dhcp snooping binding on S1 and S6**

![](media/image6.png)

**show port-security interface fa0/1 on S1**

![](media/image7.png)

**show spanning-tree on S2**

## 6. Site-to-Site IPsec VPN (R2 and R11)

The tunnel protects traffic between 10.10.10.0/29 and 10.10.10.32/29.

| Parameter            | Value                       |
|----------------------|-----------------------------|
| IKE encryption       | AES-256                     |
| Authentication       | Pre-shared key              |
| Diffie-Hellman group | 5                           |
| IPsec transform set  | ESP AES-256, ESP SHA-HMAC   |
| Interesting traffic  | ACL 101                     |
| Peers                | 10.10.10.70 and 10.10.10.82 |

**Verification:** ping 10.10.10.34 from PC1, then run show crypto isakmp sa (expected state QM_IDLE) and show crypto ipsec sa (encrypted and decrypted counters should increase).

![](media/image8.png)

**ping PC1 to PC11**

![](media/image9.png)

**show crypto ipsec sa on R2**

## 7. Zone-Based Policy Firewall (R6)

| Zone pair  | Inspected protocols   |
|------------|-----------------------|
| IN to OUT  | TCP, UDP, ICMP        |
| OUT to DMZ | HTTP, HTTPS, FTP, DNS |

The zone pairs are named in-out and out-dmz, and use the class maps inside and server. Other traffic between zones is dropped. There is no IN to DMZ pair, so PC5 cannot reach the web server with the current configuration.

**Verification:** browsing to www.projectr16.com from PC9 should succeed. Pinging 10.10.10.58 from outside should fail.

![](media/image10.png)

**web page opened from PC9**

![](media/image11.png)

**show policy-map type inspect zone-pair sessions on R6**

## 8. ASA Firewall

| Interface | Security level | Address      |
|-----------|----------------|--------------|
| inside    | 100            | 10.10.10.49  |
| dmz       | 50             | 10.10.10.41  |
| outside   | 0              | 10.10.10.102 |

The ACL named OUTSIDE is applied inbound on the outside interface and permits only HTTP, HTTPS and FTP to Server0. SSH is allowed from the inside network.

**Verification:** an outside host should reach http://10.10.10.42 but should not reach PC12.

![](media/image12.png)

**web access to Server0 from outside**

![](media/image13.png)

**failed access to PC12 from outside**

![](media/image14.png)

**show access-list on ASA0**

## 9. Intrusion Prevention (R4)

IOS IPS rule IOSIPS is applied inbound on the link from R9. All signature categories are retired except ios_ips basic.

**Verification:** show ip ips all should show the rule, the interface and the active signatures.

![](media/image15.png)

**show ip ips all on R4**

## 10. Access Control Lists (R7)

| Source                 | Allowed outbound from the LAN      |
|------------------------|------------------------------------|
| S9 (.146)              | SSH replies, NTP and syslog to .12 |
| PC6–PC8 (.147–.149)    | Ping only                          |
| PC9, PC10 (.150, .151) | Ping, HTTP, HTTPS, DNS             |

ACL 100 is applied inbound on the serial link. It blocks ICMP echo and spoofed source ranges and permits other traffic, including OSPF. ACL 101 is applied inbound on the LAN interface. The LAN runs IPv4 and IPv6 (dual stack), and no IPv6 ACL is applied, so IPv6 traffic is not filtered on R7.

![](media/image16.png)

**blocked web access from PC6**

![](media/image17.png)

**show access-lists on R7**

## 11. Device Management Security

### 11.1 Common hardening

Routers use enable secret, service password-encryption, a minimum password length of 8, SSH version 2, a login banner, a 5-minute idle timeout and login blocking (3 failures in 60 seconds blocks logins for 120 seconds). CDP is disabled on the routers and switches, and they use authenticated NTP and send logs to 10.10.10.12.

### 11.2 AAA (R3)

Login methods are tried in this order: TACACS+, RADIUS, local. The next method is used only when the previous server does not respond.

R10 and R12 use local AAA authentication.

![](media/image18.png)

**SSH login to R3 using a TACACS+ user**

![](media/image19.png)

**AAA service settings on the TACACS+ and RADIUS servers**

### 11.3 Role-based CLI (R1)

| View  | Purpose                      |
|-------|------------------------------|
| view1 | Ping and basic show commands |
| view2 | Interface configuration      |
| view3 | Routing and OSPF diagnostics |

![](media/image20.png)

**enable view NETOPS_VIEW and the available commands**

## 12. Network Services

| Service     | Server      | Notes                                                       |
|-------------|-------------|-------------------------------------------------------------|
| DNS and web | 10.10.10.58 | www.projectr16.com                                          |
| Syslog      | 10.10.10.12 | Configured on the routers and switches; not on ASA0         |
| NTP         | 10.10.10.12 | Authenticated; configured on the routers, switches and ASA0 |

![](media/image21.png)

**Syslog server messages**

![](media/image22.png)

**show ntp status on R3**

## 13. Known Limitations

IP Source Guard (S1, S6), and the banner and logging commands on ASA0, are not supported in the Packet Tracer version used. S1 and S6 still use DHCP snooping, Dynamic ARP Inspection and port security, which only partly cover the role of IP Source Guard.

R6 has no DMZ to OUT zone pair, so NTP and syslog traffic from switch S7 cannot reach 10.10.10.12.

## 14. Test Summary

| \#  | Test                   | Expected result            | Actual result |
|-----|------------------------|----------------------------|---------------|
| 1   | OSPF adjacencies       | FULL                       |               |
| 2   | DHCP on VLAN 10 and 20 | Address assigned           |               |
| 3   | VPN ping PC1 to PC11   | Success, traffic encrypted |               |
| 4   | PC9 opens the web site | Success                    |               |
| 5   | PC6 opens the web site | Blocked                    |               |
| 6   | PC5 opens the web site | Blocked                    |               |
| 7   | Outside to Server0 web | Success                    |               |
| 8   | Outside to PC12        | Blocked                    |               |
| 9   | SSH to R3 with TACACS+ | Success                    |               |

## 
