# Dynamic NAT and PAT

## 📌 Overview

This lab demonstrates two different PAT (Port Address Translation) configurations using Cisco Packet Tracer:

1. **PAT using a NAT Pool:** Translates traffic from `192.168.1.0/24` using a dynamically allocated address from a configured NAT pool.
2. **PAT using an Exit Interface:** Translates traffic from `192.168.2.0/24` using the IP address of the router's outside interface.

Both configurations allow multiple internal devices to share translated public-facing addresses through NAT overload.

## 🌐 Network Topology

![Network Topology](Topology.png)

### IP Addressing

| Device / Interface | IP Address |
|---|---|
| Router2 Gi0/0 | 192.168.1.254/24 |
| Router2 Gi0/1 | 192.168.2.254/24 |
| Router2 Gi0/2 | 10.0.1.2/30 |
| Server1 | 10.0.1.1/30 |
| PC4 | 192.168.1.1/24 |
| PC5 | 192.168.1.2/24 |
| PC6 | 192.168.2.1/24 |
| PC7 | 192.168.2.2/24 |

## ⚙️ NAT Configuration

### 1. Interface Configuration

```cisco
interface gigabitEthernet0/0
 ip nat inside

interface gigabitEthernet0/1
 ip nat inside

interface gigabitEthernet0/2
 ip nat outside
```

### 2. PAT Using a NAT Pool

First, an access list identifies the inside network `192.168.1.0/24`.

```cisco
access-list 1 permit 192.168.1.0 0.0.0.255
```

Configure the NAT pool:

```cisco
ip nat pool POOL1 10.10.1.1 10.10.1.254 netmask 255.255.255.0
```

Apply NAT overload using the pool:

```cisco
ip nat inside source list 1 pool POOL1 overload
```

This configuration translates matching inside addresses using addresses allocated from POOL1, with overload enabled.

### 3. PAT Using an Exit Interface

Create an access list for the second inside network:

```cisco
access-list 2 permit 192.168.2.0 0.0.0.255
```

Configure PAT using the router's outside interface:

```cisco
ip nat inside source list 2 interface gigabitEthernet0/2 overload
```

Instead of allocating addresses from a NAT pool, this configuration uses the IP address assigned to Gi0/2.

## 🔍 Verification

The following command displays NAT translation entries:

```cisco
show ip nat translations
```

The following command displays NAT statistics, inside/outside interfaces, and dynamic mappings:

```cisco
show ip nat statistics
```

![NAT Translations](NAT-Translations.png)

### Observations

The translation table demonstrates both configurations:

- Entries using `10.10.1.1` as the inside global address correspond to the NAT pool configuration.
- Entries using `10.0.1.2` as the inside global address correspond to interface-based PAT.
- Multiple ICMP translations are displayed with different identifiers, allowing multiple ICMP sessions to be tracked.

## 📦 PDU Analysis

### 1. PAT Using a NAT Pool — PC4

![PAT Pool PDU](PAT-Pool-PDU.png)

This capture examines the ICMP Echo Reply (Type 0) passing through Router2.

**Inbound interface:** Gi0/2  
**Outbound interface:** Gi0/0

| Field | Inbound | Outbound |
|---|---|---|
| Source IP | 10.0.1.1 | 10.0.1.1 |
| Destination IP | 10.10.1.1 | 192.168.1.1 |
| Source MAC | 0090.0CDD.7DCD | 0003.E40A.5B01 |
| Destination MAC | 0003.E40A.5B03 | 0000.0C6B.13E6 |

**Observations:**

- The destination IP is translated from `10.10.1.1` back to `192.168.1.1`.
- The source IP remains unchanged.
- Router2 rewrites the Layer 2 MAC addresses for the outgoing Ethernet frame.
- The NAT pool configuration is verified through the inside global address.

### 2. PAT Using an Exit Interface — PC6

![Interface PAT PDU](PAT-Interface-PDU.png)

This capture examines the ICMP Echo Reply (Type 0) for PC6.

**Inbound interface:** Gi0/2  
**Outbound interface:** Gi0/1

| Field | Inbound | Outbound |
|---|---|---|
| Source IP | 10.0.1.1 | 10.0.1.1 |
| Destination IP | 10.0.1.2 | 192.168.2.1 |
| Source MAC | 0090.0CDD.7DCD | 0003.E40A.5B02 |
| Destination MAC | 0003.E40A.5B03 | 0010.1140.B850 |

**Observations:**

- The destination IP is translated from `10.0.1.2` back to `192.168.2.1`.
- The source IP remains unchanged.
- Router2 rewrites the Layer 2 MAC addresses for the outgoing frame.
- The inside global address is the IP address of Gi0/2, demonstrating interface-based PAT.

## 🎯 What I Practiced

- Configuring NAT inside and outside interfaces.
- Configuring PAT using a NAT pool.
- Configuring PAT using an exit interface.
- Using standard access lists to identify inside networks.
- Enabling NAT overload.
- Verifying translations using `show ip nat translations`.
- Inspecting ICMP NAT translations and PDU details.
- Understanding Layer 3 address translation and Layer 2 MAC rewriting.

**File:** `dynamicNat-PAT.pkt`
