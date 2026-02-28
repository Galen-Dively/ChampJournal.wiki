# Lab 4.2 — VyOS Firewall Commands

Commands used specifically in the Network Firewalls lab for fw01 and fw-mgmt configuration.

---

## fw01 — Zone Creation

```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
commit
save
```

---

## fw01 — WAN ↔ DMZ Firewalls

```
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name DMZ-to-WAN default-log

# Zone assignments
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
commit
save
```

### Allow HTTP inbound to web01
```
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 destination address <web01-IP>
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
commit
save
```

### Allow established connections back out (DMZ → WAN)
```
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established enable
set firewall ipv4 name DMZ-to-WAN rule 1 state related enable
commit
save
```

---

## fw01 — DMZ ↔ LAN Firewalls

```
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name LAN-to-DMZ default-log

# Zone assignments
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
commit
save
```

### Allow Wazuh agent ports (DMZ → LAN)
```
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
commit
save
```

### Allow established back (LAN → DMZ)
```
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established enable
set firewall ipv4 name LAN-to-DMZ rule 1 state related enable
commit
save
```

### Allow wks01 HTTP to web01 and mgmt01 SSH to DMZ (LAN → DMZ)
```
set firewall ipv4 name LAN-to-DMZ rule 10 action accept
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 10 destination address <web01-IP>
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80

set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 20 source address <mgmt01-IP>
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
commit
save
```

### Allow established back (DMZ → LAN)
```
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established enable
set firewall ipv4 name DMZ-to-LAN rule 1 state related enable
commit
save
```

---

## fw01 — LAN ↔ WAN Firewalls

```
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log

# Allow LAN to initiate any WAN connection
set firewall ipv4 name LAN-to-WAN rule 10 action accept

# Allow established back (WAN → LAN)
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state established enable
set firewall ipv4 name WAN-to-LAN rule 1 state related enable

# Zone assignments
set firewall zone WAN from LAN firewall name LAN-to-WAN
set firewall zone LAN from WAN firewall name WAN-to-LAN
commit
save
```

---

## fw-mgmt — Zone Creation

```
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface <eth?>   # verify with: show interfaces
set firewall zone MGMT member interface <eth?>  # verify with: show interfaces
commit
save
```

---

## fw-mgmt — LAN ↔ MGMT Firewalls

```
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name LAN-to-MGMT default-log
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN default-log
```

### LAN → MGMT Rules
```
# Established return traffic
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established enable
set firewall ipv4 name LAN-to-MGMT rule 1 state related enable

# Wazuh agent ports from any LAN host
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514,1515

# mgmt01 → Wazuh HTTPS dashboard
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 20 source address <mgmt01-IP>
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443

# mgmt01 → Wazuh SSH
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 30 source address <mgmt01-IP>
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22
commit
save
```

### MGMT → LAN Rules
```
# Established return traffic
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established enable
set firewall ipv4 name MGMT-to-LAN rule 1 state related enable

# Allow MGMT to initiate any connection to LAN/DMZ
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
commit
save
```

### Zone Assignments
```
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
set firewall zone LAN from MGMT firewall name MGMT-to-LAN
commit
save
```

---

## Debugging Commands

### Watch firewall drops live
```bash
tail -f /var/log/messages | grep <FIREWALL-NAME>
tail -f /var/log/messages | grep WAN
tail -f /var/log/messages | grep DMZ
```

### Show specific firewall rules
```
show firewall ipv4 name <firewall_name>
```

### Show all zone policies
```
show firewall zone-policy
```

### Show interfaces (to identify eth assignments)
```
show interfaces
```

---

## Zone Assignment Logic (Quick Reference)

| Traffic Direction | Zone to configure | `from` value | Firewall name |
|---|---|---|---|
| LAN → DMZ | DMZ zone | from LAN | LAN-to-DMZ |
| DMZ → LAN | LAN zone | from DMZ | DMZ-to-LAN |
| LAN → WAN | WAN zone | from LAN | LAN-to-WAN |
| WAN → LAN | LAN zone | from WAN | WAN-to-LAN |
| WAN → DMZ | DMZ zone | from WAN | WAN-to-DMZ |
| DMZ → WAN | WAN zone | from DMZ | DMZ-to-WAN |
| LAN → MGMT | MGMT zone | from LAN | LAN-to-MGMT |
| MGMT → LAN | LAN zone | from MGMT | MGMT-to-LAN |
