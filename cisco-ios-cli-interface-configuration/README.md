# LAB 1: Cisco IOS CLI Modes, Interface Configuration and Troubleshooting  (DATE: 2026/11/16)
**Difficulty:** Easy

## Overview

This hands-on lab demonstrates basic Cisco IOS command-line navigation, IPv4 interface configuration, and interface status verification using Cisco Packet Tracer.

The objective is to understand the different IOS command modes, configure a network interface, and troubleshoot a basic interface activation issue.

## Lab Objectives

- Navigate between Cisco IOS command modes.
- Configure an IPv4 address and subnet mask on a router interface.
- Identify an issue.
- Understand the purpose of the `no shutdown` command.
- Verify interface configuration and operational status.
- Identify and correct a basic interface configuration issue.

## Technologies and Tools

- Cisco Packet Tracer - Cisco IOS CLI - IPv4 - Router interface configuration - Basic network troubleshooting

- ## Practical Demonstration

The hands-on video demonstrates the lab execution, including:

- Cisco IOS command-line navigation, interface configuration, configuration verification, identification of the intentionally introduced issue,
  troubleshooting and correction, real-time, narrated demonstration in English, showing the configuration process while explaining each command.

**Video:** [Watch the hands-on demonstration](https://lnkd.in/p/dgQmYHUF])

## Cisco IOS Commands Practiced

| Commands | Purpose |
|---|---|
| `enable` | Enter Privileged EXEC mode. |
| `configure terminal` | Enter Global Configuration mode. |
| `interface \<interface\>` | Enter Interface Configuration mode. |
| `ip address \<address\> \<subnet-mask\>` | Assign an IPv4 address and subnet mask. |
| `no shutdown` | Administratively enable an interface. |
| `show ip interface brief` | Display interface IP addresses and operational status. |
| `show running-config` | Display the current running configuration. |

## Topology

``` Router ------ PC ```

<img width="422" height="266" alt="image" src="https://github.com/user-attachments/assets/a65672ce-453b-4887-8e99-36adda8a5e00" />

(The lab consists of a single Cisco router directly
connected to a PC through an Ethernet connection.

The router's gigabitethernet0/0/0 interface is configured
with the IPv4 address 192.168.1.1)

## What I did (Step by step)

## Step-by-Step Configuration and Troubleshooting

### Step 1 – Access Router0's CLI

I opened Router0 in Cisco Packet Tracer and accessed its **CLI (Command-Line Interface)** to begin configuring the router through Cisco IOS commands.

<img width="713" height="639" alt="Captura de tela 2026-12-01 222020" src="https://github.com/user-attachments/assets/d25674c4-10ab-43ce-a66b-6061791682b2" />

### Step 2 – Enter Privileged EXEC Mode

I typed the following command to enter Privileged EXEC Mode:

```bash
enable
```

This mode provides access to privileged commands, including diagnostic and configuration-related commands that are not available in User EXEC Mode.

### Step 3 – Enter Global Configuration Mode

I entered Global Configuration Mode to make changes to the router's configuration:

```bash
configure terminal
```
<img width="519" height="158" alt="Captura de tela 2026-12-01 221936" src="https://github.com/user-attachments/assets/997a184a-8a67-4f9f-923c-889a3dd77cd2" />

This mode allows me to configure different aspects of the router, including its interfaces, IP addressing, and other network settings.

### Step 4 – Select the GigabitEthernet0/0/0 Interface

I selected the router's GigabitEthernet0/0/0 interface to configure its network settings:

```bash
interface gigabitethernet0/0/0
```

This command takes me into Interface Configuration Mode, where I can apply settings specifically to this interface.
<img width="628" height="276" alt="Captura de tela 2026-12-01 221321" src="https://github.com/user-attachments/assets/823354b3-bf81-436f-b9d8-d6410737d4f0" />

### Step 5 – Assign a Static IPv4 Address

I manually assigned an IPv4 address and subnet mask to the selected interface:

```bash
ip address 192.168.1.1 255.255.255.0
```

I used this command to configure a static IPv4 address instead of relying on DHCP. The address identifies the interface on the network, while the subnet mask (`255.255.255.0`) defines the network portion of the address.

### Step 6 – Exit Configuration Mode

After completing the IP address configuration, I returned to Privileged EXEC Mode:

```bash
end
```

This command exits the configuration modes and returns directly to Privileged EXEC Mode, allowing me to execute verification commands.

### Step 7 – Verify the Interface Status

I used the following command to check the router's interface information:

```bash
show ip interface brief
```
<img width="686" height="480" alt="Captura de tela 2026-12-01 222241" src="https://github.com/user-attachments/assets/abc0b176-9be4-46df-b0e3-abf9cb4ff30c" />

This command displays a summary of the router's interfaces, including:

- **Interface:** The interface name.
- **IP-Address:** The IPv4 address assigned to the interface.
- **OK?:** Indicates whether the IP address is considered valid.
- **Method:** Shows how the IP address was obtained or configured.
- **Status:** Indicates the interface's physical or administrative status.
- **Protocol:** Indicates whether the line protocol is operational.

I noticed that GigabitEthernet0/0/0 had the correct IP address assigned, and its method was displayed as `manual`, confirming that I had configured the address manually.

However, its status was `administratively down`, indicating that the interface was administratively disabled.

This meant that assigning the IP address alone was not enough to enable the interface.

### Step 8 – Return to Global Configuration Mode

To investigate and correct the issue, I entered Global Configuration Mode again:

```bash
configure terminal
```

This allowed me to access the interface configuration and change its administrative state.

### Step 9 – Select the Interface Again

I selected the same GigabitEthernet0/0/0 interface:

```bash
interface gigabitethernet0/0/0
```

This returned me to Interface Configuration Mode, where I could enable the interface.

### Step 10 – Enable the Interface

I used the following command to administratively enable the interface:

```bash
no shutdown
```

This command removes the administrative shutdown state and allows the interface to become operational, provided that the physical connection and other necessary conditions are correct.
<img width="642" height="511" alt="image" src="https://github.com/user-attachments/assets/b9692336-4cba-4fd8-a4e2-be13b5d3eaba" />

### Step 11 – Exit Configuration Mode

After enabling the interface, I returned to Privileged EXEC Mode:

```bash
end
```

### Step 12 – Verify the Results

Finally, I executed the verification command again:

```bash
show ip interface brief
```

This time, GigabitEthernet0/0/0 displayed:

- **IP-Address:** `192.168.1.1`
- **Method:** `manual`
- **Status:** `up`
- **Protocol:** `up`

The interface was now operational, confirming that the administrative shutdown issue had been resolved successfully.
<img width="643" height="335" alt="Captura de tela 2026-12-01 222445" src="https://github.com/user-attachments/assets/bb3ed4df-f91f-4eb4-a0fe-47b9a55221ed" />

### Final Result

I successfully configured a static IPv4 address on Router0's GigabitEthernet0/0/0 interface, identified an administrative shutdown issue using `show ip interface brief`, and resolved it with the `no shutdown` command.

This exercise helped me understand the different Cisco IOS CLI modes, basic interface configuration, IPv4 addressing, and how to use verification commands to identify and troubleshoot interface connectivity issues.


## Cisco IOS Commands Practiced

| Commands | Purpose |
|---|---|
| `enable` | Enter Privileged EXEC mode. |
| `configure terminal` | Enter Global Configuration mode. |
| `interface \<interface\>` | Enter Interface Configuration mode. |
| `end` | Returns directly to Privileged EXEC Mode. |
| `ip address \<address\> \<subnet-mask\>` | Assign an IPv4 address and subnet mask. |
| `no shutdown` | Administratively enable an interface. |
| `show ip interface brief` | Display interface IP addresses and operational status. |
| `show running-config` | Display the current running configuration. |

## Screenshots

Screenshots documenting the lab will also be available in the `screenshots/` directory.

## Repository Contents

- `README.md` — Lab documentation
- `screenshots/` — Screenshots of the topology, configuration, and verification
- `configuration/` — Practiced commands and configuration notes
- `video/` — Link to the practical demonstration

## Key Learning Outcome

This lab strengthened my understanding of Cisco IOS command modes, router interface configuration, verification commands, and the importance of troubleshooting through observable network status rather than assumptions.
