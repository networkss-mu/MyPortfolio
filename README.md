VLAN & VLSM SUBNETTING PROJECT – PROJECT 01
==========================================

OVERVIEW
--------
This project demonstrates the implementation of VLANs and VLSM-based
subnetting on a Cisco Layer 2 switch. The goal is to logically separate
departments, efficiently allocate IP address space, and verify VLAN
isolation.

The lab was completed using Cisco Packet Tracer and represents an
entry-level network engineering portfolio project.


NETWORK SCENARIO
----------------
A small office network consists of three departments:

- Finance
- IT
- HR

Each department must:
- Be placed in a separate VLAN
- Use a unique IP subnet
- Communicate only with devices in the same VLAN


DEVICES USED
------------
- 1 x Cisco 2960 Switch
- 6 x PCs
- Cisco Packet Tracer


VLAN DESIGN
-----------
VLAN 30 - Finance
  Ports: Fa0/1 - Fa0/2

VLAN 20 - IT
  Ports: Fa0/3 - Fa0/4

VLAN 10 - HR
  Ports: Fa0/5 - Fa0/6

Note:
VLAN 1 was not used for end devices (best practice).


IP ADDRESSING & VLSM SUBNETTING
-------------------------------
VLSM (Variable Length Subnet Masking) was used to allocate IP addresses
based on host requirements while minimizing wasted address space.

VLAN 30 - Finance (30 hosts)
  Network Address : 192.168.10.0/27
  Subnet Mask    : 255.255.255.224
  Usable IPs     : 192.168.10.1 - 192.168.10.30
  Broadcast      : 192.168.10.31

VLAN 20 - IT (20 hosts)
  Network Address : 192.168.10.32/27
  Subnet Mask    : 255.255.255.224
  Usable IPs     : 192.168.10.33 - 192.168.10.62
  Broadcast      : 192.168.10.63

VLAN 10 - HR (10 hosts)
  Network Address : 192.168.10.64/28
  Subnet Mask    : 255.255.255.240
  Usable IPs     : 192.168.10.65 - 192.168.10.78
  Broadcast      : 192.168.10.79


SWITCH CONFIGURATION SUMMARY
----------------------------
- VLANs were created and named
- Access ports were assigned to the correct VLANs
- Unused switch ports were shut down for basic security
- Configuration was saved to NVRAM

Configuration file included:
  VLAN Switch Configuration.txt


VERIFICATION AND TESTING
-----------------------
Commands used:
  - show vlan brief
  - ping

Results:
  - Devices within the same VLAN can communicate successfully
  - Devices in different VLANs cannot communicate

This confirms correct VLAN segmentation and isolation.


BASIC SECURITY MEASURES
----------------------
- Unused switch ports were administratively shut down
- VLAN 1 was not used for end devices


EVIDENCE PROVIDED
-----------------
- Packet Tracer topology screenshot
- VLAN configuration screenshots
- show vlan brief output
- Successful and failed ping test screenshots


KEY CONCEPTS
------------
What is a VLAN?
A VLAN (Virtual Local Area Network) logically separates devices into
different broadcast domains on the same physical switch.

Why are VLANs used?
VLANs improve security, reduce broadcast traffic, enhance performance,
and simplify network management.

How does VLSM support VLAN design?
VLSM allows different subnet sizes based on host requirements, making
IP address allocation more efficient.

What happens if all devices are in VLAN 1?
This results in a large broadcast domain, reduced security, and poor
scalability. It is not recommended in enterprise networks.


SKILLS DEMONSTRATED
------------------
- VLAN configuration
- VLSM subnetting
- IP addressing
- Cisco IOS CLI
- Network segmentation
- Basic switch security
- Network verification and troubleshooting


PROJECT STATUS
--------------
Completed - Entry-level networking portfolio project
