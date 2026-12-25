# 🌐 NetPractice
 
> *"Why can't my computer talk to that computer?"*
> A project where you fix broken networks until everything can finally talk to everything.
---
 
## 🤔 What is this project?
 
**NetPractice** is a networking project . You get a browser-based simulator with a series of broken networks: computers, switches, routers, and the internet, all wired together but misconfigured.
 
Your job: **fix the IP addresses, subnet masks, and routing tables** so that every device can reach the ones it should.
 
No code to write. No Makefile. Just you, a pile of binary, and a lot of "wait, why is this red?"
 
---
 
## 🎯 What I learned
 
### The big picture: how data travels
- The **OSI model** (7 layers) and the **TCP/IP model** (4 layers), and how they map to each other
- **Encapsulation**: data gets wrapped in a new header at each layer (segment → packet → frame)
- The three kinds of addresses and what each one identifies:
 
| Address | Layer | Identifies | Changes along the path? |
|---|---|---|---|
| **Port** | Transport (4) | Which program | No |
| **IP** | Network (3) | Which machine, anywhere | No (end to end) |
| **MAC** | Data Link (2) | Which neighbor, next hop | Yes, every hop |
 
### The skills NetPractice actually tests
- **IPv4 addressing** and reading addresses in binary
- **Subnet masks and CIDR notation** (`/24`, `/26`, `/30`...)
- Computing the **network address**, **broadcast address**, and **usable host range**
- **Switches vs routers**: a switch joins devices in *one* network, a router connects *different* networks
- **Default gateways** and **routing tables**
- Using the **default route** (`0.0.0.0/0`) to reach the internet
- **Private IP ranges** (RFC 1918) and why they exist
 
### Bonus theory
- TCP's **three-way handshake** (SYN → SYN-ACK → ACK)
- **TCP vs UDP**, and why DNS prefers UDP
- **ARP**: how an IP gets turned into a MAC address
- **IP classes vs CIDR**: why the old classful system was retired
 
---
 
## 🫣 The cheat sheet I wish I had on day one
 
### Subnetting in 10 seconds
Host bits = `32 − prefix`. Usable hosts = `2^(host bits) − 2`.
 
| CIDR | Mask | Block size | Usable hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
 
**Block size = 256 − the interesting octet of the mask.**
 
### Worked example: `172.16.5.130/26`
1. A /26 means blocks of **64** in the last octet: 0, 64, 128, 192
2. 130 falls in the **128–191** block
3. Network address → `172.16.5.128`
4. Broadcast → `172.16.5.191`
5. Usable range → `172.16.5.129` to `172.16.5.190`
 
---
 
## ✅ The golden rules (the checklist I ran on every level)
 
1. **Both ends of a link must be in the same subnet**, with the same mask.
2. **Never assign the network or broadcast address** to a device.
3. **No duplicate IPs** in the same network.
4. **A switch has no IP.** All devices on it share one subnet.
5. **A router has one interface per network**, and each interface sits in a *different* subnet.
6. **The gateway must be inside your own subnet.** You can only send to what you can reach directly.
7. **A route's next hop must be directly reachable** from one of the router's interfaces.
8. **For the internet, use a default route** `0.0.0.0/0` pointing toward it.
9. **Stay in private ranges** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) for internal networks.
 
---

 
## 📚 Why this matters
 
Almost everything on the internet depends on these basics. Before a web page loads, a **DNS lookup** finds the IP, **TCP** opens a connection, **routers** forward packets hop by hop, and **ARP** resolves each local delivery. NetPractice made that invisible machinery visible, and now I can debug "why can't A reach B?" from the first principles instead of by trial and error.
 
---
 
## 📝 Note
 
This repository documents what I learned. It contains explanations and cheat sheets rather than level answers, because the point of the project is to work them out yourself.
 
---
 
*Made by ❤️* 