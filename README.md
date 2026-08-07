# Layer-2-Infrastructure-Security-Implementation
# Layer 2 Infrastructure Security Implementation

## 🛡️ Executive Summary
Local Area Networks (LANs) are inherently vulnerable to physical and protocol-level internal attacks. This module documents the deployment of **Port Security** and **DHCP Snooping** on the core switch layer to eliminate physical device hijacking and Rogue DHCP Man-in-the-Middle (MitM) attacks.

---

## 🔒 1. Port Security (Physical & MAC Layer Defense)

### 🎯 Objective
Prevent unauthorized hardware (e.g., rogue laptops, unauthorized switches/routers) from gaining access to internal network VLANs when plugged into corporate wall jacks.

### 🧠 Key Concepts
* **Maximum MAC Address Limit:** Restricted host access ports to exactly `1` physical hardware address.
* **Sticky MAC Learning:** Dynamically binds the first valid MAC address traversing the port into the switch running configuration.
* **Violation Mode (`shutdown`):** Instantly forces the port into an `err-disabled` state upon detecting an unauthorized MAC address.

### 🛠️ Configuration (Bulk Deployment)
Applied across user access ports (`Fa0/1 - Fa0/4` and `Fa0/6 - Fa0/24`), explicitly bypassing the router uplink (`Fa0/5`):

```ciscoshell
Main_Switch# configure terminal
Main_Switch(config)# interface range fastethernet 0/1 - 4, fastethernet 0/6 - 24
Main_Switch(config-if-range)# switchport mode access
Main_Switch(config-if-range)# switchport port-security
Main_Switch(config-if-range)# switchport port-security maximum 1
Main_Switch(config-if-range)# switchport port-security mac-address sticky
Main_Switch(config-if-range)# switchport port-security violation shutdown
Main_Switch(config-if-range)# end
```
### 🔬 Error-Disabled Port Recovery Procedure
If an authorized port triggers a false-positive violation, reset the interface latch using:
```ciscoshell
Main_Switch(config)# interface fastethernet 0/1
Main_Switch(config-if)# shutdown
Main_Switch(config-if)# no shutdown
```
## 🛡️ 2. DHCP Snooping (Protocol Security & Anti-MitM)

### 🎯 Objective
Prevent rogue DHCP servers from handing out fake IP configurations (fake gateways) to intercept user traffic via Man-in-the-Middle (MitM) attacks.

### 🧠 Key Concepts
* **Untrusted Ports (Default):** All access ports (`Fa0/1 - Fa0/4`, `Fa0/6 - Fa0/24`). The switch blocks any downstream DHCP Server responses (`DHCP OFFER`, `DHCP ACK`) originating from these ports.
* **Trusted Ports:** Whitelisted interfaces (`Fa0/5`) connecting directly to legitimate network DHCP servers/routers.

### 🛠️ Configuration
Activated globally, assigned to client VLANs, and whitelisted on the router uplink:

```ciscoshell
Main_Switch# configure terminal

! --- Activate global snooping engine ---
Main_Switch(config)# ip dhcp snooping

! --- Specify monitored client VLANs ---
Main_Switch(config)# ip dhcp snooping vlan 10,20

! --- Whitelist legitimate router uplink ---
Main_Switch(config)# interface fastethernet 0/5
Main_Switch(config-if)# ip dhcp snooping trust
Main_Switch(config-if)# end
