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

(The lab consists of a single Cisco router directly
connected to a PC through an Ethernet connection.

The router's gigabitethernet0/0/0 interface is configured
with the IPv4 address 192.168.1.1)

## What I did (Step by step)

| Step | Action |
|---|---|
| `enable` | Enter Privileged EXEC mode. |
| `configure terminal` | Enter Global Configuration mode. |
| `interface <interface>` | Enter Interface Configuration mode. |
| `ip address <address> <subnet-mask>` | Assign an IPv4 address and subnet mask. |
| `no shutdown` | Administratively enable an interface. |
| `show ip interface brief` | Display interface IP addresses and operational status. |
| `show running-config` | Display the current running configuration. |


## Practical Demonstration

The hands-on video demonstrates the lab execution, including:

- Cisco IOS command-line navigation
- Interface configuration
- Configuration verification
- Identification of the intentionally introduced issue
- Troubleshooting and correction

**Video:** [Watch the hands-on demonstration](https://lnkd.in/p/dgQmYHUF])

## Screenshots

Screenshots documenting the lab will be available in the `screenshots/` directory.

## Repository Contents

- `README.md` — Lab documentation
- `screenshots/` — Screenshots of the topology, configuration, and verification
- `configuration/` — Practiced commands and configuration notes
- `video/` — Link to the practical demonstration

## Key Learning Outcome

This lab strengthened my understanding of Cisco IOS command modes, router interface configuration, verification commands, and the importance of troubleshooting through observable network status rather than assumptions.
