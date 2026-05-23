
# CompTIA A+ Core 2 Lab: Linux Network Diagnostics & Package Management

## 🎯 Objective
The purpose of this lab session was to perform comprehensive network interface audits, test end-to-end internet connectivity, resolve a missing utility dependency using native package management tools, and map external packet routing.
## 📸 Lab Proof
![Network Lab Results](image1.png)
## 🛠️ Linux Utilities Utilized
* `ping` - Network connectivity verification (ICMP Echo)
* `dig` - Domain Name System (DNS) resolution audit
* `apt` (Advanced Package Tool) - Software repository updates and deployment
* `sudo` - SuperUser privilege elevation for administrative tasks
* `traceroute` - Network path latency and hop analysis

## 💻 Technical Steps Performed

1. **Local Connectivity Verification:** Executed a 4-packet constraint test (`ping -c 4 8.8.8.8`) targeting a public DNS root. Verified 0% packet loss, confirming a stable layer-3 connection pathway.
2. **DNS Architecture Mapping:** Queried public host records using `dig google.com` to isolate target A-records. Verified functional internal DNS resolver operation mapping directly to target external host IP addresses.
3. **Administrative Package Deployment:** Identified a missing system utility dependency (`traceroute`). Utilized `sudo apt update` to synchronize package cache signatures before deploying the required tool binary cleanly using `sudo apt install traceroute -y`.
4. **Path Optimization Audit:** Deployed the newly installed routing tool to trace a packet path across 17 distinct layer-3 hops to the target infrastructure host, analyzing packet drop behaviors and security firewall configurations (`* * *`) along the route.
