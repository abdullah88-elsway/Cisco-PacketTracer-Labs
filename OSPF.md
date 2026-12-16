# OSPF Lab:

A Cisco Packet Tracer lab that connects two LANs through two routers using OSPF as the dynamic routing protocol.

## Topology

![Network topology](assets/TOPOLOGY.png)

Router0 is configured as `R1` and Router1 as `R2` (both Cisco 2911).

## Addressing Table

| Device  | Interface     | IP Address | Subnet Mask     | Default Gateway |
|---------|---------------|------------|-----------------|-----------------|
| R1      | Gi0/0         | 10.0.0.1   | 255.255.255.0   | -               |
| R1      | Gi0/1         | 1.1.1.1    | 255.255.255.252 | -               |
| R2      | Gi0/0         | 1.1.1.2    | 255.255.255.252 | -               |
| R2      | Gi0/1         | 20.0.0.1   | 255.255.255.0   | -               |
| Laptop0 | FastEthernet0 | 10.0.0.2   | 255.255.255.0   | 10.0.0.1        |
| Laptop1 | FastEthernet0 | 20.0.0.2   | 255.255.255.0   | 20.0.0.1        |

## Step 1: Configure the Router Interfaces

### R1

```
enable
configure terminal
hostname R1
interface gi0/0
 ip address 10.0.0.1 255.255.255.0
 no shutdown
interface gi0/1
 ip address 1.1.1.1 255.255.255.252
 no shutdown
end
```

![R1 Gi0/0 configuration](assets/make%20int%202%20R1.png)

![R1 Gi0/1 configuration](assets/make%20int%20R1.png)

### R2

```
enable
configure terminal
hostname R2
interface gi0/0
 ip address 1.1.1.2 255.255.255.252
 no shutdown
interface gi0/1
 ip address 20.0.0.1 255.255.255.0
 no shutdown
end
```

![R2 Gi0/0 configuration](assets/interface%20R2.png)

![R2 Gi0/1 configuration](assets/int%20R2.png)

## Step 2: Configure the Laptops

### Laptop0

![Laptop0 IP address](assets/ip%20lap1.png)

![Laptop0 default gateway](assets/Df%20lap1.png)

### Laptop1

![Laptop1 IP address](assets/ip%20lap%202.png)

![Laptop1 default gateway](assets/Df%20lap%202.png)

## Step 3: Configure OSPF

A wildcard mask of `0.0.0.0` matches one exact address, so each `network` command enables OSPF on a single interface.

### R1

```
router ospf 1
 network 10.0.0.1 0.0.0.0 area 0
 network 1.1.1.1 0.0.0.0 area 0
```

![R1 OSPF configuration](assets/R1%20ospf.png)

### R2

```
router ospf 1
 network 1.1.1.2 0.0.0.0 area 0
 network 20.0.0.1 0.0.0.0 area 0
```

![R2 OSPF configuration](assets/make%20ospf%20R2.png)

## Verification

### Interface status on R1

```
show ip interface brief
```

![R1 interface status](assets/show%20int%20R1.png)

### OSPF neighbors and interfaces

```
show ip ospf neighbor
show ip ospf interface brief
```

R1:

![R1 OSPF neighbor and interfaces](assets/show%20ospf%20and%20neighbor%20R1.png)

R2:

![R2 OSPF neighbor and interfaces](assets/show%20ospf%20int%20and%20neighbor%20R2.png)

### End-to-end connectivity

From Laptop0 (10.0.0.2) to Laptop1 (20.0.0.2):

```
ping 20.0.0.2
```

![Ping from Laptop0 to Laptop1](assets/ping%20virfy.png)

## Results

- Laptop0 reaches Laptop1 with 4 of 4 replies (0% loss). The TTL of 126 shows the packets crossed two routers.

- The adjacency between R1 and R2 reached the `FULL` state.
- On the link between the routers, R1 is the DR and R2 is the BDR.
- The router IDs are 10.0.0.1 (R1) and 20.0.0.1 (R2). With no manual router ID or loopback, OSPF picks the highest active interface address.
- R2 has the higher router ID but is not the DR. DR election is non-preemptive, so this is most likely because R1 was already active on the link.

#Think you
