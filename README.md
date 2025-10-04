# Lab 03: Networking Fundamentals: Subnetting & Routing

## Overview

This lab provides a hands-on understanding of fundamental networking concepts, specifically IP addressing, subnetting, and basic routing. Participants will design a network, calculate subnets, and configure basic routing to enable communication between different network segments.

## Technologies Used

*   Conceptual Network Design (Diagrams)
*   IP Subnet Calculators (online or manual)
*   Optional: Network Simulation Software (e.g., Cisco Packet Tracer, GNS3) for practical implementation
*   Git & GitHub

## Learning Objectives

Upon completion of this lab, you will be able to:

*   Understand IP addressing schemes (IPv4).
*   Perform subnetting calculations to divide a network into smaller segments.
*   Design a simple network topology with multiple subnets.
*   Configure basic static routing between different subnets.
*   Explain the role of routers and switches in a network.

## Lab Structure

```
.gitignore
README.md
network_design.md  # Document your network design and subnet calculations
```

## Setup Instructions

This lab is primarily conceptual and can be completed with diagrams and documentation. If you wish to implement it practically, you will need:

1.  **Network Simulation Software:** Install Cisco Packet Tracer or GNS3, or use a cloud environment to simulate virtual networks.
2.  **Basic Understanding of Network Devices:** Familiarity with configuring routers and switches (even virtually).

## Lab Tasks

### Task 1: Network Requirement Analysis

Imagine a small company with the following departments and host requirements:

*   **Management:** 10 hosts
*   **Sales:** 25 hosts
*   **Engineering:** 50 hosts
*   **Guest Wi-Fi:** 30 hosts
*   **Servers:** 5 hosts

The company has been allocated the IP block `192.168.10.0/24`.

### Task 2: Subnet Design and Calculation

*   Using the allocated IP block, design a subnetting scheme that accommodates all departments with room for future growth (e.g., 25% overhead).
*   For each subnet, calculate:
    *   Network Address
    *   Subnet Mask (in CIDR and dotted decimal)
    *   First Usable Host IP
    *   Last Usable Host IP
    *   Broadcast Address
    *   Number of Usable Hosts
*   Document your calculations and chosen subnet assignments in `network_design.md`.

### Task 3: Network Topology Diagram

*   Create a clear network topology diagram illustrating:
    *   All departments and their assigned subnets.
    *   Routers connecting the subnets.
    *   (Optional) Switches within each subnet.
    *   IP addresses assigned to router interfaces.
*   You can use drawing tools (e.g., draw.io, Lucidchart) or simple ASCII art in `network_design.md`.

### Task 4: Basic Routing Configuration (Conceptual or Simulated)

*   Describe the static routing configurations needed on the central router(s) to ensure all subnets can communicate with each other.
*   If using simulation software, implement these configurations and verify connectivity (e.g., using `ping` or `traceroute`).
*   Document the routing table entries or configuration commands in `network_design.md`.

## Expected Outcome

By the end of this lab, you will have a well-documented network design, including subnet calculations and a topology diagram. If simulated, you will demonstrate successful inter-subnet communication. The `README.md` should summarize your approach and link to `network_design.md`.

## Contribution

Feel free to fork this repository, implement your solutions, and submit pull requests. Constructive feedback and improvements are always welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

