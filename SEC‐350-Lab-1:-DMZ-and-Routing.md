# Lab 1: DMZ and Routing

## Goal of Lab
The goal of this lab is to network a vyos firewall, web server, road warrior(Device outside the lan), and log server. For this lab both the web server and log server will be in the DMZ zone. The outcome of this lab should be a working firewall that can access DMZ, WAN, and LAN, a configured DMZ with web server and log server, web server sending logs to the log server, connection from the road warrior to the web server inside the DMZ. This will require lots of networking including routing, dns forwarding, and network address translation.

## Issues Encountered
Throughout this lab I only encountered one issue, at first the assignment was missing an argument for a command that was throwing errors. After the command had been solved the rest was easy.

## What I did
For this section specifically for this lab I will not go as in depth with the commands as I will in future labs, this is because the commands used in the setup I already know by heart.

For each machine used except fw01 (web01, rw01, log01)
* Create sudo user `galen`
* Change champuser and root password
* Configure Network (netplan and nmtui)
* Changed Hostname

### RW01
Networked the road warrior to the WAN using netplan.

Create Route to DMZ

Used to confirm access to web01 via http aswell as ssh

### FW01
Added network interface for: LAN, WAN, and DMZ

Configured interfaces with addresses from our spreadsheet

Setup DNS Forwarding from DMZ to WAN

Setup NAT for DMZ to WAN/Any address

Commands Used are listed here
[VYOS commands](https://github.com/Galen-Dively/ChampJournal/wiki/SEC%E2%80%90350-VYOS)

### WEB01
Installed httpd

Started and enabled httpd

Set firewall rules for httpd using firewall-cmd (ports 80tcp/443tcp)

Set Syslog Config [Can be found here](https://github.com/Galen-Dively/ChampJournal/wiki/SEC350-syslog#on-monitored-systems)

### LOG01
All command used for setting up rsyslog are here: [Syslog Log Server](https://github.com/Galen-Dively/ChampJourna
## Network Diagram After Lab
<img width="691" height="558" alt="Untitled Diagram-Page-1 drawio" src="https://github.com/user-attachments/assets/7ba51a3a-b735-47ee-a87e-611de5b57fdb" />
l/wiki/SEC350-syslog#on-log-server)
