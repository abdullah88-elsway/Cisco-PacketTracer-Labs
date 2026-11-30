# Static Route Lab (Cisco Packet Tracer)

In this lab, I connected two separate networks using two routers (`Router0` and `Router1`) and configured **Static Routing** between them so that end devices in both networks can communicate and ping each other.

---

## 1. Topology & Network Breakdown

The topology consists of: **First Laptop (`Laptop0`) -> First Router (`R0`) -> Second Router (`R1`) -> Second Laptop (`Laptop1`)**.

* **First Network:** `10.0.0.0/24`
  * **First Laptop (`Laptop0`) IP:** `10.0.0.2` (with Default Gateway `10.0.0.1`).
  * **Router `R0`:**
    * First Interface (`gi0/0`) connected to the first network with IP: `10.0.0.1`
    * Second Interface (`gi0/1`) connected to the second router with IP: `1.1.1.1/30`

* **Second Network:** `20.0.0.0/24`
  * **Router `R1`:**
    * First Interface (`gi0/0`) connected to the first router with IP: `1.1.1.2/30`
    * Second Interface (`gi0/1`) connected to the second network with IP: `20.0.0.1`
  * **Second Laptop (`Laptop1`) IP:** `20.0.0.2` (with Default Gateway `20.0.0.1`).

### Topology Before Enabling Interfaces
![topology](assets/topology.png)

### Topology After Enabling Interfaces
![topology2](assets/topology2.png)

---

## 2. First Laptop (`Laptop0`) Configuration

I accessed `Laptop0`, assigned it the IP address `10.0.0.2`, and set its Default Gateway to `10.0.0.1` (the IP address of `R0`'s interface connected to it):

* **IP Configuration:**
![ip lap0](assets/ip%20lap0.png)

* **Default Gateway Configuration:**
![DW lap0](assets/DW%20lap0.png)

---

## 3. Second Laptop (`Laptop1`) Configuration

I accessed `Laptop1`, assigned it the IP address `20.0.0.2`, and set its Default Gateway to `20.0.0.1` (the IP address of `R1`'s interface connected to it):

* **IP Configuration:**
![ip lap1](assets/ip%20lap1.png)

* **Default Gateway Configuration:**
![DW lap1](assets/DW%20lap1.png)

---

## 4. First Router (`R0`) Configuration

I accessed the CLI of `Router0`, changed its hostname to `R0`, and configured both interfaces:
* Interface `gi0/0` was assigned `10.0.0.1` with Subnet Mask `255.255.255.0` and enabled using `no shutdown`.
* Interface `gi0/1` was assigned `1.1.1.1` with Subnet Mask `255.255.255.252` (`/30`) and enabled using `no shutdown`.

* **Configuring `gi0/0` on `R0`:**
![R0 config gi0](assets/R0%20config%20gi0.png)

* **Configuring `gi0/1` on `R0`:**
![R0 config gi1](assets/R0%20config%20gi1.png)

---

## 5. Second Router (`R1`) Configuration

I accessed the CLI of `Router1`, changed its hostname to `R1`, and configured both interfaces:
* Interface `gi0/0` was assigned `1.1.1.2` with Subnet Mask `255.255.255.252` (`/30`) and enabled using `no shutdown`.
* Interface `gi0/1` was assigned `20.0.0.1` with Subnet Mask `255.255.255.0` and enabled using `no shutdown`.

* **Configuring `gi0/0` on `R1`:**
![R1 config gi0](assets/R1%20config%20gi0.png)

* **Configuring `gi0/1` on `R1`:**
![R1 config gi1](assets/R1%20config%20gi1.png)

---

## 6. Testing Connectivity (Ping) Before Static Routing

Before configuring static routes, I tested connectivity across the network:

1. **Pinging the Default Gateway (`10.0.0.1`) from `Laptop0`:** The ping succeeded since both are in the same local network.
![ping g0](assets/ping%20g0.png)

2. **Pinging `R1` (`1.1.1.2`) from `R0`:** The ping succeeded with an 80% success rate (4 out of 5 packets), which is normal for the initial ARP resolution.
![ping R1 gi0](assets/ping%20R1%20gi0.png)

3. **Pinging `Laptop1` (`20.0.0.2`) from `Laptop0` (`10.0.0.2`):** The ping failed with `Destination host unreachable` because `R0` does not yet have a route to the `20.0.0.0/24` network.
![ping lap1 from lap0](assets/ping%20lap1%20from%20lap0.png)

---

## 7. Configuring Static Routes on Both Routers

To allow both routers to reach the remote networks, I added the `ip route` command on each router:

* **On Router `R0`:** Configured `R0` to reach network `20.0.0.0` (`255.255.255.0`) via the next-hop IP `1.1.1.2`:
```text
R0(config)#ip route 20.0.0.0 255.255.255.0 1.1.1.2
