# AWS Basics: Core Networking & Web Architecture

Welcome to the **Basics** module of the AWS training repository. Before diving deep into cloud services like EC2, VPC, or Route 53, it is essential to understand how traditional web infrastructure and networking protocols function. 

This document breaks down the fundamental concepts of Client-Server architecture, system tiers, DNS, Load Balancing, and network protocols.

---

## 1. Client-Server Architecture

At its core, the internet operates on an **Asking and Giving** model. 
* **Client:** The device or software (like a Web Browser) that requests a resource.
* **Server:** The machine that responds with the requested resource/information.
* **Network:** The medium through which clients and servers communicate.

![Client Server Architecture](1.png)

---

## 2. System Architecture Tiers

System architectures are categorized based on how components (frontend, backend logic, and databases) are physically or logically separated.

### 1-Tier Architecture
* **Definition:** Everything runs on a single machine. The website, browser, and server logic exist on the same local environment.
* **Use Case:** Primarily used by developers working on a local machine (`localhost`).
* **Production Status:** **DEAD** — Cannot be scaled or shared with external users.

![1-Tier Architecture](2.png)

### 2-Tier Architecture
* **Definition:** Multiple clients connect to a single backend machine hosting both the **Application** and the **Database** together.
* **Limitations:** Running your app logic and database on the same system leads to resource contention ("fighting" for RAM/CPU). This causes crashes, high buffering, freezes, and slow performance under load.
* **Production Status:** **BIG NO FOR PROD**. It is highly vulnerable to hackers and performance bottlenecks.

![2-Tier Architecture](3.png)

### 3-Tier & N-Tier Architecture
* **Definition:** The modern industry standard. It isolates responsibilities into distinct layers:
  1. **Client Layer:** The user interface/browser making public requests.
  2. **Application Layer (Private):** Hosts the actual code execution (Java, .NET, Python) using application servers like Tomcat or IIS.
  3. **Database Layer (Private):** Dedicated servers where data is safely stored (MySQL, Oracle, MSSQL).
* **Security Rule:** The Application and Database layers should **always** remain in a private network, never directly exposed to the internet.

![3-Tier Architecture](4.png)

---

## 3. How the Web Works: DNS & Request Lifecycle

Devices on a network locate each other using unique identifiers:
* **IP (Internet Protocol):** The unique identifier for a device in a network.
* **Host Name:** The human-readable name of a server (e.g., `google.com`).

### Domain Name System (DNS)
DNS acts as the address book of the internet, converting Hostnames to IPs and vice versa. When you search for a website, your request traverses a hierarchy to resolve the IP address:

1. **Local DNS / `/etc/hosts`:** Checks if the local machine already knows the IP.
2. **Root Name Server (RNS):** Directs the request toward Top Level Domains (`.com`, `.org`, `.in`).
3. **Name Server / SOA (Start of Authority):** Identifies the exact domain registry and returns the final destination IP.

![DNS and Network Flow](5.png)
![DNS TLD Resolution](6.png)

---

## 4. Traffic Management & Security

### Load Balancer (LB)
A mechanism that distributes incoming network traffic across multiple backend servers (e.g., Server 1, Server 2, Server 3). This prevents any single server from becoming a bottleneck and ensures high availability. Traffic distribution often follows methods like **Round Robin**.

Additionally, modern Load Balancers manage **SSL Termination**, intercepting user requests on public ports (Port 80) and securely routing them to application instances listening on internal ports (e.g., Port 8080).

![Load Balancer Basics](7.png)
![Port Translation via LB](9.png)

### Firewall
A security system that controls incoming and outgoing network traffic based on predetermined rules (**Allow / Deny**), effectively stopping unauthorized access.

---

## 5. Protocols & Common Ports

Network protocols define the rules for transmitting data packets securely across hosts.

| Protocol | Full Name | Default Port | Description | Security |
| :--- | :--- | :--- | :--- | :--- |
| **HTTP** | HyperText Transfer Protocol | `80` | Transfers clear/plain text data between browser and server. | ❌ Not Secure |
| **HTTPS** | HyperText Transfer Protocol Secure | `443` | Encrypted HTTP traffic using SSL/TLS certificates. |  Secure |
| **SSH** | Secure Shell | `22` | Used to connect securely to Linux Machines. |  Secure |
| **RDP** | Remote Desktop Protocol | `3389` | Used to connect to Windows Machines via a GUI. |  Secure |

### HTTP Status Codes
* `200`: Page Found / Success
* `404`: Page Not Found
* `500`: Internal Server Error
* `503`: Service Unavailable

---

## 6. The OSI Model & Transport Layer

Data moves through a standardized 7-layer hierarchy known as the **OSI Model**. 

![OSI 7 Layers](10.png)

### Transport Layer Protocols (Layer 4)
* **TCP (Transmission Control Protocol):** Acts like a reliable bridge or tracking system between hosts. It establishes a steady connection to guarantee all data packets arrive safely. **(Reliable)**
* **UDP (User Datagram Protocol):** Sends data packets continuously without establishing a strict tracking connection. **(Fast, but Unreliable)**

![TCP over IP Lifecycle](8.png)

---
*Next Step: Proceed to the AWS practical implementation folders to map these network concepts to cloud infrastructure resources like ALB, Route 53, and Security Groups.*
