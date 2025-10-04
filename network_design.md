# Network Design and Subnet Calculations

## Company Network Requirements

*   **Management:** 10 hosts
*   **Sales:** 25 hosts
*   **Engineering:** 50 hosts
*   **Guest Wi-Fi:** 30 hosts
*   **Servers:** 5 hosts

Allocated IP Block: `192.168.10.0/24`

## Subnet Design and Calculation

To accommodate the departments with a 25% overhead for future growth, we will calculate the required number of hosts for each department and then determine the smallest subnet mask that can support it.

| Department    | Required Hosts (with 25% overhead) | Minimum Hosts Needed | Smallest CIDR | Subnet Mask     | Network Address   | First Usable IP   | Last Usable IP    | Broadcast Address | Usable Hosts |
|---------------|------------------------------------|----------------------|---------------|-----------------|-------------------|-------------------|-------------------|-------------------|--------------|
| Engineering   | 50 * 1.25 = 62.5 => 63             | 62                   | /26           | 255.255.255.192 | 192.168.10.0      | 192.168.10.1      | 192.168.10.62     | 192.168.10.63     | 62           |
| Guest Wi-Fi   | 30 * 1.25 = 37.5 => 38             | 30                   | /26           | 255.255.255.192 | 192.168.10.64     | 192.168.10.65     | 192.168.10.126    | 192.168.10.127    | 62           |
| Sales         | 25 * 1.25 = 31.25 => 32            | 30                   | /27           | 255.255.255.224 | 192.168.10.128    | 192.168.10.129    | 192.168.10.158    | 192.168.10.159    | 30           |
| Management    | 10 * 1.25 = 12.5 => 13             | 14                   | /28           | 255.255.255.240 | 192.168.10.160    | 192.168.10.161    | 192.168.10.174    | 192.168.10.175    | 14           |
| Servers       | 5 * 1.25 = 6.25 => 7               | 6                    | /29           | 255.255.255.248 | 192.168.10.176    | 192.168.10.177    | 192.168.10.182    | 192.168.10.183    | 6            |

## Network Topology Diagram (Conceptual)

```mermaid
graph TD
    A[Internet] --> B(Router 1)
    B --> C{Switch - Engineering}
    B --> D{Switch - Guest Wi-Fi}
    B --> E{Switch - Sales}
    B --> F{Switch - Management}
    B --> G{Switch - Servers}

    C --> H[Engineering Workstations (192.168.10.1-62)]
    D --> I[Guest Wi-Fi Devices (192.168.10.65-126)]
    E --> J[Sales Workstations (192.168.10.129-158)]
    F --> K[Management Workstations (192.168.10.161-174)]
    G --> L[Servers (192.168.10.177-182)]

    subgraph Engineering Subnet (192.168.10.0/26)
        C
        H
    end

    subgraph Guest Wi-Fi Subnet (192.168.10.64/26)
        D
        I
    end

    subgraph Sales Subnet (192.168.10.128/27)
        E
        J
    end

    subgraph Management Subnet (192.168.10.160/28)
        F
        K
    end

    subgraph Servers Subnet (192.168.10.176/29)
        G
        L
    end

    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#ccf,stroke:#333,stroke-width:2px
    style D fill:#ccf,stroke:#333,stroke-width:2px
    style E fill:#ccf,stroke:#333,stroke-width:2px
    style F fill:#ccf,stroke:#333,stroke-width:2px
    style G fill:#ccf,stroke:#333,stroke-width:2px
```

## Basic Routing Configuration (Conceptual)

Router 1 would be configured with interfaces in each of the subnets, acting as the default gateway for each. Static routes would be configured on Router 1 to direct traffic between these subnets and to the Internet.

**Router 1 Interface IP Assignments:**

*   **Engineering Interface:** `192.168.10.62` (or `192.168.10.1`)
*   **Guest Wi-Fi Interface:** `192.168.10.126` (or `192.168.10.65`)
*   **Sales Interface:** `192.168.10.158` (or `192.168.10.129`)
*   **Management Interface:** `192.168.10.174` (or `192.168.10.161`)
*   **Servers Interface:** `192.168.10.182` (or `192.168.10.177`)

**Example Routing Table Entries (Simplified):**

| Destination Network   | Next Hop / Interface |
|-----------------------|----------------------|
| 192.168.10.0/26       | Interface to Engineering |
| 192.168.10.64/26      | Interface to Guest Wi-Fi |
| 192.168.10.128/27     | Interface to Sales   |
| 192.168.10.160/28     | Interface to Management |
| 192.168.10.176/29     | Interface to Servers |
| 0.0.0.0/0 (Default)   | Interface to Internet |

This configuration ensures that all internal subnets can communicate with each other and access the internet through Router 1.
