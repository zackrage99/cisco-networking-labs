# Static NAT – One-to-One Mapping

## Lab Overview

This lab demonstrates **Static NAT (Network Address Translation)** using Cisco Packet Tracer.

Two internal hosts are assigned permanent one-to-one NAT mappings, allowing external devices to communicate with them using their translated IP addresses.

## Network Topology

![Static NAT Topology](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-16-Static-NAT-One-to-One/topology.png)

## IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| PC0 | Fa0 | 192.168.1.1/24 |
| PC1 | Fa0 | 192.168.1.2/24 |
| Router0 | Gig0/0 | 192.168.1.254/24 |
| Router0 | Gig0/1 | 192.168.2.1/24 |
| Server0 | Fa0 | 192.168.2.2/24 |

## 1. NAT Inside and Outside Configuration

GigabitEthernet0/0 connects to the internal network, while GigabitEthernet0/1 connects to the external network.

```cisco
interface gig0/0
 ip nat inside
exit

interface gig0/1
 ip nat outside
exit
```

## 2. Static NAT Configuration

Two static mappings were configured on Router0:

```cisco
ip nat inside source static 192.168.1.1 10.10.0.1
ip nat inside source static 192.168.1.2 10.10.0.2
```

## 3. NAT Translation Table

| Inside Local | Inside Global |
|---|---|
| 192.168.1.1 | 10.10.0.1 |
| 192.168.1.2 | 10.10.0.2 |

The NAT translation table also displays dynamic ICMP entries generated during the ping testing.

![NAT Translations](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-16-Static-NAT-One-to-One/NAT-Translations.png)

## 4. Connectivity Testing

From Server0 (`192.168.2.2`), I pinged the translated address of PC0 (`10.10.0.1`).

The ping was successful, confirming that the router correctly translates the destination address and forwards the traffic to the internal host.

![ICMP Ping Test](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-16-Static-NAT-One-to-One/ICMP-Ping-Test.png)

## 5. Packet Inspection – Return ICMP Echo Reply

Using Packet Tracer's PDU inspection, I examined the return ICMP Echo Reply traveling from Server0 toward PC0.

### Router0 Packet Inspection

- **Flow Direction:** Server0 (`192.168.2.2`) → Router0 → PC0 (`192.168.1.1`).
- **Ingress Interface:** GigabitEthernet0/1.
- **Received Source IP:** `192.168.2.2`.
- **Received Destination IP:** `10.10.0.1`.
- **ICMP Type:** 0 (Echo Reply).
- **Egress Interface:** GigabitEthernet0/0.
- **Destination Translation:** `10.10.0.1` → `192.168.1.1`.

Router0 translates the destination IP address back to PC0's inside local address before forwarding the return packet.

![NAT Return Packet Inspection](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-16-Static-NAT-One-to-One/NAT-Return-Packet-Inspection.png)

## 6. Verification Commands

```cisco
show ip nat translations
show ip nat statistics
show running-config
```

