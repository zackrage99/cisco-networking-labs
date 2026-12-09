# Switch Port Security – Cisco Packet Tracer

## Overview

This lab demonstrates different Cisco Switch Port Security configurations, including:

- Dynamic Secure MAC Address Learning
- Static Secure MAC Address Configuration
- Sticky MAC Address Learning
- Maximum Secure MAC Address Limitation
- Port Security Aging
- Port Security Violation Modes (Shutdown, Protect, and Restrict)

The purpose of this lab is to understand how port security controls which devices are allowed to communicate through specific switch ports and how the switch reacts when an unauthorized device attempts to access the network.

## Network Topology

The topology consists of two switches, one router, and multiple PCs connected to different access ports.

![Network Topology](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-18-Port-Security/topology.png)

---

## 1. Switch1 – Dynamic Secure MAC Address

### Interface Fa0/1

**Configuration:**

```cisco
interface fa0/1
 switchport mode access
 switchport port-security
```

### Explanation

Here, I enabled port security on interface Fa0/1 without manually specifying any MAC addresses.

I wanted the switch to dynamically learn the MAC address of PC0 when it first sends traffic through this interface.

I did not configure an aging time or change the aging type because I wanted the dynamically learned secure MAC address to remain on the interface without being automatically removed.

By default, the maximum number of secure MAC addresses is 1, the aging time is 0 (aging disabled), and the violation mode is shutdown.

### Violation Mode: Shutdown

The default violation mode is shutdown.

If an unauthorized device sends a frame through this interface, the switch will:

- Place the interface into the err-disabled state.
- Generate a syslog message.
- Increment the security violation counter.

**Important:** Although I used `write memory` to save the running configuration, the dynamically learned secure MAC address is not saved as part of the startup configuration.

If the switch restarts, the dynamically learned address will be lost. The first device that subsequently sends traffic through this port can become the new dynamically learned secure MAC address.

I also wanted to configure err-disabled recovery, but Packet Tracer does not support the required recovery command in this lab.

---

## 2. Switch1 – Dynamic Secure MAC with Aging

### Interface Fa0/2

**Configuration:**

```cisco
interface fa0/2
 switchport mode access
 switchport port-security
 switchport port-security aging time 180
 switchport port-security violation protect
```

### Explanation

On this interface, I enabled port security and configured an aging time of 180 seconds.

The switch dynamically learns the connected device's MAC address and treats it as a secure dynamic MAC address.

I did not manually configure an aging type, so the default aging type remains **absolute**.

### Aging Type: Absolute

Absolute aging means that the aging timer starts when the secure MAC address is learned.

After 180 seconds, the dynamically learned secure MAC address is removed, regardless of whether the device is still sending traffic.

Once the address is removed, another device can be learned on that interface.

**Important:** Saving the configuration using `write memory` saves the port security configuration, including the 180-second aging timer, but does not save the dynamically learned secure MAC address.

If the switch restarts, the dynamically learned MAC address will be lost, while the configured aging timer will remain in the startup configuration.

### Violation Mode: Protect

I configured protect mode because I wanted the switch to discard traffic received from unauthorized MAC addresses without generating syslog messages.

In this mode:

- Unauthorized traffic is discarded.
- The interface remains operational.
- No syslog message is generated.
- The security violation counter is not incremented.

---

## 3. Switch0 – Static Secure MAC Addresses

### Interface Fa0/1

**Configuration:**

```cisco
interface fa0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address 0060.3EA5.4D65
 switchport port-security mac-address 0030.F2CE.C392
 switchport port-security violation restrict
```

### Explanation

On this interface, I wanted to allow only two specific devices.

Instead of allowing the switch to dynamically learn MAC addresses, I manually configured two static secure MAC addresses.

- PC2: `0060.3EA5.4D65`
- PC5: `0030.F2CE.C392`

I also configured the maximum number of secure MAC addresses to 2.

This means that only these two configured MAC addresses are authorized to use this interface.

### Aging Behavior

The static secure MAC addresses are configured manually and remain in the running configuration.

The default aging time is 0, which means aging is disabled.

Therefore, the configured secure MAC addresses do not expire through the aging mechanism.

The aging type is absolute by default, but with aging disabled, the aging type has no practical effect.

After saving the configuration using `write memory`, these static MAC address entries remain available after a switch restart.

### Violation Mode: Restrict

I selected restrict mode because I wanted unauthorized traffic to be discarded while keeping the interface operational.

Unlike protect mode, restrict mode also:

- Generates a syslog message.
- Increments the security violation counter.
- Can generate SNMP notifications.

The interface does not enter the err-disabled state.

---

## 4. Switch0 – Sticky Secure MAC Address

### Interface Fa0/2

**Configuration:**

```cisco
interface fa0/2
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security violation protect
```

### Explanation

On this interface, I wanted the switch to dynamically learn the MAC address of PC3 and automatically convert it into a sticky secure MAC address.

Unlike ordinary dynamic secure MAC learning, sticky learning allows the dynamically learned MAC address to become part of the running configuration.

The maximum number of secure MAC addresses is 1 by default, so only one secure MAC address is allowed on this interface.

### Why Sticky MAC?

Sticky MAC learning combines the convenience of dynamic learning with the persistence of static configuration.

When PC3 sends traffic through the interface:

1. The switch learns PC3's MAC address.
2. The dynamically learned address becomes a sticky secure MAC address.
3. The sticky address is added to the running configuration.
4. After executing `write memory`, the address is saved to the startup configuration.

This means that the sticky MAC address can remain configured even after the switch restarts.

### Violation Mode: Protect

I selected protect mode because I wanted the switch to discard traffic from unauthorized MAC addresses without generating syslog messages or incrementing the violation counter.

The interface remains operational.

---

## 5. Testing and Verification

After configuring port security, I performed several tests to verify that the configurations were working as expected.

### A. Verifying Switch0 Port Security

I used the following command to inspect the port security configuration and status on Switch0:

```cisco
show port-security
```

![Switch0 Port Security](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-18-Port-Security/switch0-port-security.png)

This screenshot demonstrates the port security configuration on Switch0, including the interfaces configured with static and sticky secure MAC addresses.

### B. Verifying Switch1 Port Security

I used the same command on Switch1:

```cisco
show port-security
```

![Switch1 Port Security](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-18-Port-Security/switch1-port-security.png)

This verifies the dynamic secure MAC configurations and the different aging and violation settings.

### C. Testing Unauthorized Device – PC7

To test the static secure MAC configuration on Switch0 Fa0/1, I disconnected the authorized device (PC2) and connected PC7 to the same interface.

PC7 has a different MAC address that is not included in the two manually configured secure MAC addresses.

I then attempted to ping `192.168.1.2` from PC7.

The ping failed because PC7's MAC address was not authorized on the interface.

![Unauthorized Device Ping Failed](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-18-Port-Security/unauthorized-device-ping-failed.png)

This demonstrates that port security prevents unauthorized devices from using the protected interface.

### D. Testing Authorized Device – PC2

After the previous test, I disconnected PC7 and reconnected the original authorized device (PC2) to Switch0 Fa0/1.

I attempted the ping again.

This time, the ping succeeded because PC2's MAC address was already configured as a static secure MAC address on the interface.

![Authorized Device Ping Successful](https://github.com/zackrage99/cisco-networking-labs/blob/main/Lab-18-Port-Security/authorized-device-ping-successful.png)

This confirms that the switch allows authorized devices while blocking unauthorized devices.

---

## 6. Port Security Violation Modes – Summary

| Violation Mode | Unauthorized Traffic | Interface Status | Syslog | Violation Counter |
|---|---|---|---|---|
| Shutdown | Dropped | Err-disabled | Yes | Incremented |
| Protect | Dropped | Remains up | No | Not incremented |
| Restrict | Dropped | Remains up | Yes | Incremented |

## 7. Secure MAC Address Types – Summary

| MAC Address Type | Learning Method | Saved After Restart? |
|---|---|---|
| Dynamic Secure | Automatically learned | No |
| Static Secure | Manually configured | Yes |
| Sticky Secure | Dynamically learned and added to configuration | Yes, after `write memory` |

**Note:** Sticky addresses must be saved using `write memory` to persist across a restart. Ordinary dynamically learned secure addresses are not saved in the startup configuration.

---

## Conclusion

In this lab, I practiced the main Cisco Switch Port Security features and their practical differences.

I demonstrated how to:

- Dynamically learn secure MAC addresses.
- Configure static secure MAC addresses manually.
- Use sticky learning to automatically secure and retain MAC addresses.
- Limit the maximum number of secure MAC addresses on an interface.
- Configure absolute aging for dynamically learned secure MAC addresses.
- Understand the differences between shutdown, protect, and restrict violation modes.
- Verify port security behavior by connecting both authorized and unauthorized devices.

The final tests demonstrated that an unauthorized device could not successfully use a port configured with specific static secure MAC addresses, while the authorized device could communicate normally.
