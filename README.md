# Enterprise Network Segmentation: VLAN & Inter-VLAN Routing

A multi-department enterprise network architecture designed and simulated in **Cisco Packet Tracer** to isolate Layer-2 broadcast domains across HR, IT, and Finance departments and enable controlled Layer-3 communication via Router-on-a-Stick Inter-VLAN routing.

## Network Topology
![Network Topology Diagram](topology_diagram.png.jpg)

## Architecture & VLAN Design

| VLAN ID | Department | Subnet | Default Gateway | Host IP Range (PCs) |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | HR | `192.168.1.0/24` | `192.168.1.1` | `192.168.1.10` – `192.168.1.12` |
| **VLAN 20** | IT | `192.168.2.0/24` | `192.168.2.1` | `192.168.2.10` – `192.168.2.12` |
| **VLAN 30** | Finance | `192.168.3.0/24` | `192.168.3.1` | `192.168.3.10` – `192.168.3.12` |

## Key Implementations
* **Layer-2 Segmentation:** Configured IEEE 802.1Q trunking across switches to separate broadcast domains for HR, IT, and Finance.
* **Inter-VLAN Routing:** Implemented Router-on-a-Stick sub-interfaces (`192.168.1.1`, `192.168.2.1`, and `192.168.3.1`) using 802.1Q encapsulation to route traffic between distinct subnets.
* **Verification & Testing:** Verified VLAN port assignments (`show vlan brief`), trunk encapsulation states, and end-to-end inter-departmental ICMP ping connectivity across all host ranges (available in [`my screenshots/`](my%20screenshots/)).

## Repository Contents
* `ROUTER_ON_A_STICK_topology.pkt.pkt` – Complete Cisco Packet Tracer simulation file.
* `topology_diagram.png.jpg` – Logical network topology diagram.
* `my screenshots/` – CLI configuration outputs and inter-VLAN ICMP ping test captures.

## Security Motivation & Future Research (MS Thesis)
In standard Router-on-a-Stick deployments without strict Access Control Lists (ACLs), once Inter-VLAN routing is enabled, all segmented departments can reach one another by default—exposing sensitive subnets (such as Finance and HR) to lateral movement and Layer-2 **VLAN hopping attacks**. 

My proposed Master's research addresses this limitation by transitioning from static Inter-VLAN routing to **AI-Driven Zero-Trust Inter-VLAN Routing in Software-Defined Networking (SDN)** (Mininet, Open vSwitch, Ryu Controller) for real-time anomaly detection and automated host isolation.

