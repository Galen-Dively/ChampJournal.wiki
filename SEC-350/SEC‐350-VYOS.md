# VyOS Command Reference

## Environment
| Command | Description |
|---------|-------------|
| `configure` | Enter configuration mode |
| `commit` | Apply pending changes to running config |
| `save` | Persist config to disk (survives reboot) |
| `exit` | Exit configuration mode |
| `exit discard` | Exit and discard uncommitted changes |
| `show interfaces` | Show all interface configuration and status |
| `show configuration` | Show full running configuration |
| `show configuration commands` | Show config as set commands (great for exporting) |
| `compare` | Show diff between committed and uncommitted changes |
| `discard` | Discard uncommitted changes without exiting |

---

## Interfaces

### Set Description
```
set interfaces ethernet <iface> description <description>
```

### Set IP Address
```
set interfaces ethernet <iface> address <ip_address/cidr>
```

### Set DHCP on Interface
```
set interfaces ethernet <iface> address dhcp
```

### Disable an Interface
```
set interfaces ethernet <iface> disable
```

### Show Interface Details
```
show interfaces ethernet <iface>
```

### Show Interface Statistics
```
show interfaces ethernet <iface> statistics
```

---

## Routing

### Set Static Route
```
set protocols static route <destination_net/cidr> next-hop <next_hop_ip>
```

### Set Default Route (Default Gateway)
```
set protocols static route 0.0.0.0/0 next-hop <gateway_ip>
```

### Set System Name Server (DNS)
```
set system name-server <dns_ip>
```

### Show Routing Table
```
show ip route
```

### RIP Configuration
```
set protocols rip interface <iface>
set protocols rip network <network/cidr>
set protocols rip redistribute connected
```

### Show RIP Routes
```
show ip rip
```

---

## NAT

### Add Rule Description
```
set nat source rule <rule_#> description <description>
```

### Set Outbound Interface
```
set nat source rule <rule_#> outbound-interface name <iface>
```

### Set Source Network
```
set nat source rule <rule_#> source address <source_net/cidr>
```

### Set Translation Type
```
set nat source rule <rule_#> translation address masquerade
```

**Translation Types:**
- `masquerade` — Translates source IP to the outbound interface's IP. Used when the WAN IP is dynamic. Most common for home/lab NAT.
- `<specific_ip>` — Translates to a specific static IP address.

### Show NAT Rules
```
show nat source rules
```

### Show NAT Translations (Active Sessions)
```
show nat source translations
```

---

## DNS Forwarding

### Set Listen Address
```
set service dns forwarding listen-address <listen_address>
```

### Allow Queries From Network
```
set service dns forwarding allow-from <network/cidr>
```

### Forward to System DNS
```
set service dns forwarding system
```

### Set Specific Upstream DNS Server
```
set service dns forwarding name-server <dns_ip>
```

### Show DNS Forwarding Config
```
show service dns forwarding
```

---

## Firewall

### Create Firewall Policy
```
set firewall ipv4 name <firewall_name> default-action drop
set firewall ipv4 name <firewall_name> default-log
```

### Add Firewall Rule
```
set firewall ipv4 name <firewall_name> rule <#> action accept
set firewall ipv4 name <firewall_name> rule <#> protocol tcp
set firewall ipv4 name <firewall_name> rule <#> destination port <port>
set firewall ipv4 name <firewall_name> rule <#> source address <ip>
```

### Allow Established/Related Traffic
```
set firewall ipv4 name <firewall_name> rule 1 action accept
set firewall ipv4 name <firewall_name> rule 1 state established enable
set firewall ipv4 name <firewall_name> rule 1 state related enable
```

### Create Firewall Zone
```
set firewall zone <ZONE_NAME>
set firewall zone <ZONE_NAME> member interface <iface>
```

### Assign Firewall to Zone
```
set firewall zone <ZONE_NAME> from <SOURCE_ZONE> firewall name <firewall_name>
```
> **Zone assignment logic:** The zone you're assigning TO uses `from <SOURCE>`. So traffic going FROM LAN INTO DMZ is set on the DMZ zone as `from LAN firewall name LAN-to-DMZ`.

### Show Firewall Rules
```
show firewall ipv4 name <firewall_name>
```

### Show Zone Policy
```
show firewall zone-policy
```

### Delete a Firewall Rule or Assignment
```
delete firewall ipv4 name <firewall_name> rule <#>
delete firewall zone <ZONE> from <SOURCE_ZONE> firewall name <firewall_name>
```

---

## User Management

### Change Password
```
set system login user vyos authentication plaintext-password "password"
```

### Add a New User
```
set system login user <username> authentication plaintext-password "password"
set system login user <username> level admin
```

### Show Users
```
show system login
```

---

## Logging & Syslog

### Forward Auth Events to Remote Syslog
```
set system syslog remote <syslog_server_ip> facility authpriv level info
```

### Forward All Events to Remote Syslog
```
set system syslog remote <syslog_server_ip> facility all level info
```

### View Live Firewall Logs
```
tail -f /var/log/messages | grep <firewall_name>
```

### View All Messages
```
tail -f /var/log/messages
```

### Show System Logs
```
show log
show log firewall
```

---

## System

### Set Hostname
```
set system host-name <hostname>
```

### Set Timezone
```
set system time-zone <timezone>
```

### Update VyOS Packages
```
add system image <url_to_image>
```

### Show System Info
```
show version
show system
```
