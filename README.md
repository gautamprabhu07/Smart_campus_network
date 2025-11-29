# Campus Network Design (Cisco Packet Tracer)

A fully configured campus network built in Cisco Packet Tracer, implementing VLANs, inter-VLAN routing (router-on-a-stick), dynamic routing with RIP, DHCP, DNS, port security, and end-to-end connectivity between multiple blocks (Admin, CS, Hostel, and Server).


---

## Topology Overview

The project models a small campus with three main user blocks and a central services segment:

- Admin Block (VLAN 10)
- CS Block (VLAN 20)
- Hostel Block (VLAN 30)
- Server / Services Block (VLAN 40)

Core ideas:

- Each block is mapped to a separate VLAN and IP subnet.
- Layer 2 switches provide VLAN segmentation and port security.
- Layer 3 routers provide inter-VLAN routing and dynamic routing between blocks.
- A central server provides HTTP and DNS services.
- All PCs obtain their IP configuration via DHCP.
- Multiple PCs can be placed in each block (Admin/CS/Hostel) as long as they are connected to the correct VLAN access ports.

<img width="1187" height="648" alt="image" src="https://github.com/user-attachments/assets/03b74f3b-71d1-427b-8f0a-5e6822b44624" />


---

## Features and Concepts Implemented

- IP address classes, subnetting and CIDR/VLSM
- VLANs and switchport modes (access and trunk)
- Inter-VLAN routing using router-on-a-stick
- Dynamic routing with RIP v2 between routers
- DHCP for automatic IP assignment on all user VLANs
- DNS for name resolution to the HTTP server
- Port security (sticky MAC, violation mode restrict) on edge ports
- End-to-end testing (ping, traceroute, HTTP access, DNS lookups)

---

## Logical Design

IP scheme (example, adjust if you changed it):

- VLAN 10 – Admin Block: `10.26.10.0/24`
- VLAN 20 – CS Block: `10.26.20.0/24`
- VLAN 30 – Hostel Block: `10.26.30.0/24`
- VLAN 40 – Server Block: `10.26.40.0/24`
- Point-to-point links between routers: `10.26.50.0/30`, `10.26.51.0/30`

Gateways (router subinterfaces, router-on-a-stick):

- Admin VLAN: `10.26.10.1`
- CS VLAN: `10.26.20.1`
- Hostel VLAN: `10.26.30.1`
- Server VLAN: `10.26.40.1` and/or `10.26.40.2` (depending on your final design)

DHCP:

- Each VLAN has a dedicated DHCP pool on the appropriate router.
- PCs are configured to use DHCP and automatically receive:
  - IP address
  - Subnet mask
  - Default gateway
  - DNS server (pointing to the server block, e.g. `10.26.40.10`)

Important note:

- Multiple PCs can be added to each block (Admin, CS, Hostel) as long as:
  - They are plugged into the correct access ports on the corresponding switch.
  - Their NICs are set to obtain an IP address via DHCP.

---

## Physical / Packet Tracer Design

Blocks:

- Admin Block:
  - PCs (e.g. PC0, PC1, PC2) connected to Switch 0 access ports in VLAN 10.
- CS Block:
  - PCs (e.g. PC3, PC4, PC5) connected to Switch 0 access ports in VLAN 20.
- Hostel Block:
  - PCs (e.g. PC6, PC7, PC8) connected to Switch 1 access ports in VLAN 30.
- Server Block:
  - Server0 connected to a VLAN 40 access port (typically on Switch 0).

Switches:

- Switch 0:
  - VLANs: 10 (Admin), 20 (CS), 40 (Server)
  - Access ports mapped to each VLAN.
  - Trunk port (Fa0/1) towards Router 1 carrying VLANs 10, 20, 40.
  - Port security enabled on access ports for PCs and server (sticky MAC, max 1, violation restrict).

- Switch 1:
  - VLANs: 30 (Hostel), 40 (Server, if extended)
  - Access ports for Hostel PCs in VLAN 30.
  - Trunk port (Fa0/1) towards Router 2 carrying VLANs 30 (and 40 if used).
  - Port security enabled on access ports for Hostel PCs.

Routers:

- Router 1:
  - Subinterfaces for VLANs 10, 20, 40 (router-on-a-stick to Switch 0).
  - DHCP pools for Admin, CS, and possibly Server VLAN.
  - RIP v2 enabled, advertising all connected subnets.

- Router 2:
  - Subinterfaces for VLANs 30 (Hostel) and optionally 40.
  - DHCP pools for Hostel (and Server if shared).
  - RIP v2 enabled, advertising Hostel and its other links.

- Router 0:
  - Acts as backbone/transition router between Router 1 and Router 2 using serial point-to-point links.
  - RIP v2 enabled on backbone subnets and (optionally) on all VLAN subnets for full route propagation.

---

## Services Configuration

HTTP:

- The HTTP service is hosted on `Server0` in the Server VLAN.
- An `index.html` file provides a brief overview of the project, network design, and technologies used.

DNS:

- DNS service runs on Server0.
- A records map friendly hostnames (e.g. `server0.campus.local`, `pcX.campus.local`) to IP addresses.
- PCs obtain the DNS server IP via DHCP and can access services using hostnames instead of raw IPs.

DHCP:

- DHCP is configured on routers for each user VLAN.
- IP ranges exclude gateway addresses and any statically assigned hosts.
- All PCs are set to DHCP, so adding more PCs to any block is just:
  - Connect to a correct VLAN access port.
  - Ensure IP config is set to DHCP.

---

## How to Use This Repository
2. Open the `.pkt` file in Cisco Packet Tracer.
3. Wait for devices to boot (few simulation seconds).
4. On each PC:
- Open Desktop → IP Configuration → make sure it is set to DHCP.
- Verify that it receives the correct IP, gateway, and DNS.
5. Test connectivity:
- Ping between PCs in different VLANs (Admin ↔ CS ↔ Hostel).
- Ping the server (e.g. `ping 10.26.40.10`).
- Open the web browser on a PC and browse to the HTTP server.
- Test DNS using hostnames (e.g. `ping server0.campus.local`).

---

## Extending the Design

- Add more PCs to any block (Admin, CS, Hostel) by:
- Connecting them to the corresponding switch’s VLAN access ports.
- Keeping them in DHCP mode.
- Add more servers (web, FTP, mail) in the Server VLAN.

---

1. Clone or download the repository:
