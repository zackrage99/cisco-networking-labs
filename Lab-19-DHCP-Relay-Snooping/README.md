# DHCP Relay and DHCP Snooping

## Overview

This lab demonstrates how to configure a DHCP Relay Agent and DHCP Snooping in Cisco Packet Tracer.

The DHCP server is located on a different network from the client devices. A router acts as a DHCP Relay Agent, forwarding DHCP requests between the clients and the DHCP server.

DHCP Snooping is also configured on the switch to protect the network against rogue DHCP servers and help mitigate DHCP starvation attacks.

## Network Topology

![DHCP Relay and Snooping Topology](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-19-DHCP-Relay-Snooping/DHCP-Relay-Snooping-Topology.png)

### IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| Router3 | GigabitEthernet0/1 | 192.168.1.254/24 |
| Router3 | GigabitEthernet0/0 | 192.168.2.1/24 |
| DHCP Server | FastEthernet0 | 192.168.2.2/24 |

- Client network: `192.168.1.0/24`
- DHCP server network: `192.168.2.0/24`
- Default gateway for clients: `192.168.1.254`

## 1. Router Configuration – DHCP Relay Agent

The router connects the client network (`192.168.1.0/24`) to the DHCP server network (`192.168.2.0/24`).

First, configure the router interfaces:

```cisco
interface gigabitEthernet0/1
ip address 192.168.1.254 255.255.255.0
no shutdown

interface gigabitEthernet0/0
ip address 192.168.2.1 255.255.255.0
no shutdown
```

Configure the DHCP Relay Agent on the interface facing the client network:

```cisco
interface gigabitEthernet0/1
ip helper-address 192.168.2.2
```

### Why use `ip helper-address`?

DHCP clients initially send DHCP Discover messages as broadcasts. Routers do not normally forward these broadcasts between different networks.

The `ip helper-address` command allows the router to receive these DHCP broadcasts and forward them as unicast messages to the DHCP server at `192.168.2.2`.

The router therefore acts as a DHCP Relay Agent, allowing clients to obtain IP addresses from a DHCP server located on another subnet.

## 2. DHCP Server Configuration

Configure the server with the following static network settings:

- IP address: `192.168.2.2`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.2.1`

Enable the DHCP service and configure the DHCP pool:

| Setting | Value |
|---|---|
| Default Gateway | 192.168.1.254 |
| Start IP Address | 192.168.1.1 |
| Subnet Mask | 255.255.255.0 |

The DHCP server assigns addresses from the `192.168.1.0/24` network to clients.

![DHCP Server Configuration](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-19-DHCP-Relay-Snooping/DHCP-Server-Configuration.png)

## 3. Switch Configuration – DHCP Snooping

Enable DHCP Snooping globally:

```cisco
ip dhcp snooping
```

Enable DHCP Snooping for VLAN 1:

```cisco
ip dhcp snooping vlan 1
```

### Why VLAN 1?

DHCP Snooping must be enabled on the VLANs where DHCP clients are connected.

This topology uses only one VLAN, VLAN 1, so there is no need to enable DHCP Snooping on additional VLANs.

### Trusted and Untrusted Ports

Configure the router-facing port as trusted:

```cisco
interface fastEthernet0/1
ip dhcp snooping trust
```

Fa0/1 connects the switch to the router, through which legitimate DHCP server responses reach the clients.

All switch ports are untrusted by default. Client-facing ports remain untrusted.

This distinction is important because DHCP Snooping checks DHCP messages arriving through switch ports:

- **Trusted ports:** Allow DHCP server messages, such as DHCPOFFER and DHCPACK.
- **Untrusted ports:** Block unauthorized DHCP server messages, helping prevent rogue DHCP servers from assigning addresses to clients.

By trusting only the uplink toward the legitimate DHCP server, the switch prevents devices connected to ordinary access ports from acting as unauthorized DHCP servers.

### DHCP Starvation Attack Protection – Rate Limiting

Configure a DHCP message rate limit of 15 packets per second on the client-facing ports:

```cisco
interface range fastEthernet0/2-3
ip dhcp snooping limit rate 15
```

**Why configure a rate limit of 15?**

A DHCP starvation attack occurs when an attacker generates a large number of DHCP requests using different or spoofed MAC addresses.

The attacker attempts to exhaust the available IP addresses in the DHCP pool, preventing legitimate clients from obtaining IP addresses.

The DHCP Snooping rate limit restricts the number of DHCP packets accepted per second on untrusted ports.

In this lab, the limit is set to 15 packets per second.

This helps mitigate DHCP starvation attacks by preventing a client-facing port from sending an excessive number of DHCP messages.

If the configured limit is exceeded, the switch can take action against the offending port according to its DHCP Snooping rate-limit behavior.

## 4. Verification – DHCP Snooping Bindings

Use the following command to display the DHCP Snooping binding table:

```cisco
show ip dhcp snooping binding
```

![DHCP Snooping Bindings](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-19-DHCP-Relay-Snooping/show%20ip%20dhcp%20snooping%20binding.png)

The output shows two dynamically learned DHCP bindings:

| MAC Address | IP Address | VLAN | Interface |
|---|---|---|---|
| 00:03:E4:7D:30:2A | 192.168.1.3 | 1 | Fa0/2 |
| 00:90:2B:8B:71:2B | 192.168.1.1 | 1 | Fa0/3 |

The binding table contains the MAC addresses, assigned IP addresses, VLAN numbers, and switch interfaces of the clients that obtained their addresses through DHCP.

This confirms that DHCP Snooping is learning and maintaining DHCP bindings.

## Key Concepts Demonstrated

- DHCP Relay Agent using `ip helper-address`.
- DHCP communication between different subnets.
- DHCP server configuration and dynamic IP allocation.
- DHCP Snooping global and VLAN configuration.
- Trusted and untrusted switch ports.
- DHCP starvation attack mitigation using rate limiting.
- DHCP Snooping binding table verification.
