# DHCP Snooping and Dynamic ARP Inspection (DAI)

## Overview

In this lab, I configured **DHCP Snooping** and **Dynamic ARP Inspection (DAI)** on two Cisco switches to improve Layer 2 network security.

The network contains two VLANs (VLAN 10 and VLAN 20), with a router configured for inter-VLAN routing and a DHCP server providing IP addresses to clients in both VLANs.

### Lab Objectives

- Configure VLANs and trunk links.
- Implement Router-on-a-Stick for inter-VLAN routing.
- Configure DHCP pools and DHCP Relay.
- Enable DHCP Snooping to prevent rogue DHCP servers.
- Configure Dynamic ARP Inspection to protect against ARP spoofing attacks.
- Configure trusted interfaces and DHCP rate limiting.

## 1. VLAN Configuration

I created two VLANs on Switch 0:

- VLAN 10
- VLAN 20

On Switch 1, I also created the same VLANs using global configuration mode:

```cisco
vlan 10
vlan 20
```

This ensures that both switches recognize the VLANs and can forward traffic belonging to them.

## 2. Trunk Configuration

I configured the following trunk ports.

**Switch 0:**

```cisco
interface fa0/1
switchport mode trunk
```

**Switch 1:**

```cisco
interface range fa0/1-2
switchport mode trunk
```

Trunk links carry traffic from multiple VLANs between network devices using IEEE 802.1Q VLAN tagging.

## 3. Router-on-a-Stick Configuration

On Router 0, I created two subinterfaces on GigabitEthernet 0/1.

```cisco
interface gig0/1.10
encapsulation dot1Q 10
ip address 192.168.1.254 255.255.255.0

interface gig0/1.20
encapsulation dot1Q 20
ip address 192.168.2.254 255.255.255.0
```

Each subinterface acts as the default gateway for its respective VLAN.

- VLAN 10: 192.168.1.254/24
- VLAN 20: 192.168.2.254/24

This configuration allows devices in different VLANs to communicate through the router.

## 4. DHCP Server Configuration

On Server 0, I configured two DHCP pools.

| DHCP Pool | Default Gateway | Starting IP |
|---|---|---|
| serverPool | 192.168.1.254 | 192.168.1.1 |
| serverPool1 | 192.168.2.254 | 192.168.2.1 |

Each pool provides IP addresses to clients belonging to its respective VLAN.

## 5. DHCP Relay Configuration

Since the DHCP server is located in a different network from the client VLANs, I configured DHCP Relay using `ip helper-address`.

On Router 0:

```cisco
interface gig0/1.10
ip helper-address 10.0.1.1

interface gig0/1.20
ip helper-address 10.0.1.1
```

The DHCP Relay Agent forwards DHCP requests from clients to the DHCP server.

This allows clients in both VLANs to obtain IP addresses from the same DHCP server, even though DHCP broadcasts normally do not cross router boundaries.

## 6. DHCP Snooping Configuration

I enabled DHCP Snooping on both switches.

**Switch 0:**

```cisco
ip dhcp snooping
ip dhcp snooping vlan 10
ip dhcp snooping vlan 20
ip dhcp snooping vlan 1

interface fa0/1
ip dhcp snooping trust

no ip dhcp snooping information option

interface range fa0/2-5
ip dhcp snooping limit rate 15
```

**Switch 1:**

```cisco
ip dhcp snooping
ip dhcp snooping vlan 10
ip dhcp snooping vlan 20
ip dhcp snooping vlan 1

interface fa0/1
ip dhcp snooping trust

no ip dhcp snooping information option
```

### Why DHCP Snooping?

DHCP Snooping protects the network against rogue DHCP servers.

It classifies switch interfaces into two categories:

- **Trusted interfaces:** Allowed to receive DHCP server messages.
- **Untrusted interfaces:** Not allowed to send DHCP server messages.

I configured the appropriate uplink interfaces as trusted so legitimate DHCP server responses can reach clients.

On Switch 0, I also configured a DHCP message rate limit of 15 packets per second on interfaces Fa0/2–Fa0/5.

This helps protect against excessive DHCP traffic and DHCP starvation attacks.

I disabled DHCP Snooping Option 82 insertion using:

```cisco
no ip dhcp snooping information option
```

## 7. Dynamic ARP Inspection (DAI)

I enabled Dynamic ARP Inspection on VLANs 10, 20, and 1 on both switches.

**Switch 0:**

```cisco
ip arp inspection vlan 10
ip arp inspection vlan 20
ip arp inspection vlan 1

interface fa0/1
ip arp inspection trust
```

**Switch 1:**

```cisco
ip arp inspection vlan 10
ip arp inspection vlan 20
ip arp inspection vlan 1

interface range fa0/1-2
ip arp inspection trust
```

### Why Dynamic ARP Inspection?

DAI protects the network against ARP spoofing and ARP poisoning attacks.

An attacker could send forged ARP messages to associate their MAC address with another device's IP address.

DAI checks ARP packets against the DHCP Snooping binding database and drops invalid ARP packets received on untrusted interfaces.

I configured trusted interfaces to allow legitimate ARP traffic to pass without normal DAI validation.

## 8. Additional ARP Validation

On both switches, I configured additional ARP validation checks:

```cisco
ip arp inspection validate dst-mac ip src-mac
```

These checks validate:

- **dst-mac:** Checks the destination MAC address in the Ethernet header against the destination MAC address in the ARP body.
- **ip:** Checks the IP addresses in the ARP packet for invalid values.
- **src-mac:** Checks the source MAC address in the Ethernet header against the sender MAC address in the ARP body.

These checks provide additional protection against forged ARP packets.

## 9. Verification

I used the following commands on Switch 0 to verify the security configurations:

**DHCP Snooping status:**

```cisco
show ip dhcp snooping
```

**DHCP Snooping binding table:**

```cisco
show ip dhcp snooping binding
```

The binding table displays dynamically learned IP-to-MAC address associations, including VLAN and interface information.

**Dynamic ARP Inspection status:**

```cisco
show ip arp inspection
```

**DAI interface configuration:**

```cisco
show ip arp inspection interfaces
```

These commands helped verify DHCP Snooping, the binding database, DAI status, and trusted interfaces.

## 10. Screenshots

### 1. Complete Network Topology

![Network Topology](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-20-DHCP-Snooping-DAI/Topology.png)

### 2. Dynamic ARP Inspection Status – Switch 0

![DAI Status SW0](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-20-DHCP-Snooping-DAI/DAI-Status-SW0.png)

### 3. DHCP Snooping Binding Table – Switch 0

![DHCP Snooping Bindings SW0](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-20-DHCP-Snooping-DAI/DHCP-Snooping-Bindings-SW0.png)

### 4. DHCP Snooping Status – Switch 0

![DHCP Snooping Status SW0](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-20-DHCP-Snooping-DAI/DHCP-Snooping-Status-SW0.png)

### 5. DAI Interface Status – Switch 0

![DAI Interfaces SW0](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-20-DHCP-Snooping-DAI/DAI-Interfaces-SW0.png)

## Conclusion

In this lab, I implemented DHCP Snooping and Dynamic ARP Inspection on two Cisco switches.

DHCP Snooping helps prevent unauthorized DHCP servers and builds a binding database containing legitimate DHCP assignments.

DAI uses this binding database to inspect ARP packets and protect the network against ARP spoofing attacks.

Together, these security features provide an additional layer of protection at Layer 2.
