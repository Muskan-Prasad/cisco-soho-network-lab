# Small Office (SOHO) Network Simulation — Cisco Packet Tracer

A functional Small Office / Home Office (SOHO) network built in **Cisco Packet Tracer** featuring two segmented departments, inter-subnet routing, automated DHCP addressing, an internal HTTP server, and wireless client connectivity.

![Network Topology](topology.png)

## Project Objectives
- Segment an office network into two subnets (**Admin** and **Sales/Wi-Fi**) connected via a central router.
- Configure router-based **DHCP pools** with static IP exclusions for network infrastructure.
- Deploy a static **HTTP Web Server** accessible across subnets.
- Integrate a **Wireless Access Point** and swap physical laptop NIC modules for wireless connectivity.
- Verify end-to-end Layer 3 reachability and application-layer HTTP access.

## Devices Used
- **1x Router:** Cisco 1941 (`Router0`)
- **2x Switches:** Cisco 2960-24TT (`Admin & Server Switch`, `Sales & Wireless Switch`)
- **1x Access Point:** `AP-PT`
- **1x Server:** `Server-PT` (HTTP Server)
- **End Devices:** 4x PCs (`PC-PT`), 1x Laptop (`Laptop-PT` with `PT-LAPTOP-NM-1W` wireless module), 1x Smartphone (`Smartphone-PT`)

## IP Addressing Plan

| Device / Interface | Network / Department | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| Router0 `Gig0/0` | Admin & Server | `192.168.10.1` | `255.255.255.0` | N/A |
| Server0 (Static) | Admin & Server | `192.168.10.2` | `255.255.255.0` | `192.168.10.1` |
| Admin PCs (DHCP) | Admin & Server | `192.168.10.10 – .254` | `255.255.255.0` | `192.168.10.1` |
| Router0 `Gig0/1` | Sales & Wi-Fi | `192.168.20.1` | `255.255.255.0` | N/A |
| Sales PCs & Wireless (DHCP) | Sales & Wi-Fi | `192.168.20.10 – .254` | `255.255.255.0` | `192.168.20.1` |

## Key Router Configuration (`Router0`)

```ios
enable
configure terminal
hostname Router0

interface gigabitEthernet 0/0
 description Connected to Admin & Server Switch
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface gigabitEthernet 0/1
 description Connected to Sales & Wireless Switch
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit

ip dhcp excluded-address 192.168.10.1 192.168.10.9
ip dhcp excluded-address 192.168.20.1 192.168.20.9

ip dhcp pool ADMIN_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.2
exit

ip dhcp pool SALES_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.10.2
exit

end
write memory

Verification & Testing
DHCP Assignment: Confirmed all wired PCs, wireless laptop, and smartphone automatically received valid IPs in their respective subnets.

Cross-Subnet Ping: Successfully pinged 192.168.10.2 and Admin PCs from Sales/Wi-Fi devices (192.168.20.x).

HTTP Access: Opened http://192.168.10.2 from the wireless laptop browser and verified the server webpage loaded.

How to Run
Download and install Cisco Packet Tracer.

Clone this repository or download soho-network-topology.pkt.

Open the .pkt file in Cisco Packet Tracer and test connectivity using any client's Command Prompt or Web Browser.
