# Syslog Configuration
## On log server
Ensure rsyslog is running: `sudo systemctl status rsyslog`

Configure Firewall 
* `sudo firewall-cmd --permanent --add-service=514/tcp`
* `sudo firewall-cmd --permanent --add-service=514/udp`
* `sudo firewall-cmd --reload`

Configure rsyslog:
* `sudo vi /etc/rsyslog.conf`
* Uncomment both the UDP and TCP syslog receptions

Restart Service:
`sudo systemctl restart rsyslog`

View messages live:
`tail -f /var/log/messages`


## On monitored systems

Ensure rsyslog is running: `sudo systemctl status rsyslog`

Create new rsyslog conf: `sudo vi /etc/rsyslog.d/<conf_name>.conf`

Add Config

Inside of the config write: `user.notice @<syslog_address>`
* user: syslog facility
* notice: syslog priority
* @: UDP
* @@: TCP

Restart Service: 
`sudo systemctl restart rsyslog`

Write a Test Message:
`logger -t test <MESSAGE>`

## Other Configurations

### Accurate  Time Data

To get accurate timedate data in syslog messages we need to edit a certain setting in `/etc/rsyslog.conf`

We are looking for the value `$ActionFileDefaultTemplate` in the configuration file and we need to comment it out using a `#`

### Logging authorization events
Access `/etc/rysylog.d/sec350.conf` and add `authpriv.* @172.16.50.5`

## Drop In Configurations

### SEC-350 Drop In Configuration
```json
module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	action(type="omfile" dynaFile="DynFile")
}
```



