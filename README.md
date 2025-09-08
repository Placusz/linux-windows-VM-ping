# linux-windows-VM-ping
**Project #1** (Networking Lab: Linux & Windows VM)

**Desc:**
  First project in my cybersecurity & cloud portfolio.

**Goals:**
  - Learn the basics of network configuration in Virtual Machines.
  - Communication test between hosts in the local network.
  - Comparison of differences between Windows and Linux network configurations.

**Tools used:**
  - VirtualBox
  - Ubuntu Server
  - Windows 10
  - ICMP (ping)

**Config:**
  1: Set up 2 VMs in Virtualbox, 1 for Windows and 1 for Linux.< br / >
  2: Change the network to **Host-Only Adapter*< br / >
  3: Setting up IPs:< br / >
    - `10.10.10.11` for Windows.< br / >
    - `10.10.10.10` for Linux.< br / >
  4: Communication test with `ping`< br / >

**screens:**

  Ping between VMs
  <img width="2430" height="800" alt="image" src="https://github.com/user-attachments/assets/4aaac915-ea3a-4f3f-b270-69aae24ebb2b" />

  Network settings in VirtualBox
  <img width="1450" height="777" alt="image" src="https://github.com/user-attachments/assets/42f7286d-954f-470a-9fc5-024385fdc8ad" />


**Problems & Solutions:**
   During this project, I encountered the error "host unreachable" while running first tests. After pinging both machines with their IP, I saw that Windows pinged itself without problems while Linux repeated its error.< br / >
   After some research, I found out that the problem was the NAT card being active. While in Windows it didn't cause any problem, in Linux it caused the "host unreachable" error, and after quickly< br / >
   fixing the issue, I restarted the VMs and pinged them again. Everything worked fine after this improvement.
  
