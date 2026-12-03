# Static Routing Lab (Cisco Packet Tracer)

## Overview

This lab connects two separate LANs through two Cisco 2911 routers using IPv4 static routing. The goal is to allow Laptop0 and Laptop1, which sit in different networks, to communicate with each other.

## Objectives

- Assign IP addresses to end devices and router interfaces
- Enable router interfaces
- Observe connectivity before any static routes are configured
- Configure static routes on both routers
- Verify end-to-end connectivity using `ping`

## Topology

```
Laptop0 ---------- Router0 (R0) ---------- Router1 (R1) ---------- Laptop1
        10.0.0.0/24              1.1.1.0/30              20.0.0.0/24
```

Links before the router interfaces are enabled:

![Topology with links down](assets/topology.png)

Links after configuration:

![Topology with links up](assets//topology2.png)

## IP Addressing Table

| Device  | Interface     | IP Address | Subnet Mask     | Default Gateway |
|---------|---------------|------------|-----------------|-----------------|
| R0      | Gi0/0         | 10.0.0.1   | 255.255.255.0   | -               |
| R0      | Gi0/1         | 1.1.1.1    | 255.255.255.252 | -               |
| R1      | Gi0/0         | 1.1.1.2    | 255.255.255.252 | -               |
| R1      | Gi0/1         | 20.0.0.1   | 255.255.255.0   | -               |
| Laptop0 | FastEthernet0 | 10.0.0.2   | 255.0.0.0       | 10.0.0.1        |
| Laptop1 | FastEthernet0 | 20.0.0.2   | 255.0.0.0       | 20.0.0.1        |

> Note: The laptops use a 255.0.0.0 mask while the router LAN interfaces use 255.255.255.0. The pings in this lab succeed, but the masks within a subnet should match, so 255.255.255.0 is the correct value for both laptops.

## Step 1: Configure Router0

```
enable
configure terminal
hostname R0
interface gi0/0
 ip address 10.0.0.1 255.255.255.0
 no shutdown
 exit
interface gi0/1
 ip address 1.1.1.1 255.255.255.252
 no shutdown
 exit
```

![R0 hostname and Gi0/0 address](assets//R0%20config%20gi0.png)

![R0 interfaces enabled and Gi0/1 configuration](assets//R0%20config%20gi1.png)

## Step 2: Configure Router1

```
enable
configure terminal
hostname R1
interface gi0/0
 ip address 1.1.1.2 255.255.255.252
 no shutdown
 exit
interface gi0/1
 ip address 20.0.0.1 255.255.255.0
 no shutdown
 exit
```

![R1 Gi0/0 configuration](assets//R1%20config%20gi0.png)

![R1 Gi0/1 configuration](assets//R1%20config%20gi1.png)

## Step 3: Configure the Laptops

### Laptop0

![Laptop0 IP address](assets//ip%20lap0.png)

![Laptop0 default gateway](assets//DW%20lap0.png)

### Laptop1

![Laptop1 IP address](assets//ip%20lap1.png)

![Laptop1 default gateway](assets//DW%20lap1.png)

## Step 4: Test Connectivity Before Static Routing

Laptop0 can reach its default gateway:

![Ping from Laptop0 to gateway](assets//ping%20g0.png)

R0 can reach R1 across the point-to-point link. The first packet is lost, which is expected while ARP resolves the next-hop MAC address:

![Ping from R0 to R1](assets//ping%20R1%20gi0.png)

Laptop0 cannot reach Laptop1. The gateway (10.0.0.1) replies with "Destination host unreachable" because R0 has no route to 20.0.0.0/24:

![Failed ping to Laptop1](assets//ping%20lap1%20from%20lap0.png)

## Step 5: Configure Static Routes

Command syntax:

```
ip route <destination-network> <subnet-mask> <next-hop-ip>
```

### Router0

```
ip route 20.0.0.0 255.255.255.0 1.1.1.2
```

![Static route on R0](assets//route1.png)

### Router1

```
ip route 10.0.0.0 255.255.255.0 1.1.1.1
```

![Static route on R1](assets//route%200.png)

## Step 6: Verify End-to-End Connectivity

Laptop0 can now reach Laptop1 with 0% packet loss. The TTL value of 126 shows that the reply passed through two routers:

![Successful ping to Laptop1](assets//ping%20lap1%20after%20route.png)

## Key Takeaways

- A router knows only its directly connected networks until it is given other routes.
- Static routes are needed in both directions so that requests and replies can both be delivered.
- The next hop is the IP address of the neighboring router's interface.
- Testing hop by hop helps locate where connectivity fails.

## Lab File

[Download the Packet Tracer file](assets//static%20route.pkt)

## Tools Used

- Cisco Packet Tracer
- Cisco 2911 Routers
