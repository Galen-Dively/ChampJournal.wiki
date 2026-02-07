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





