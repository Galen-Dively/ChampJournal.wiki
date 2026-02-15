# Helpful Commands in vyos

## Environment
`configure`: sets vyos to be in config mode

`commit`: commits changes

`save`: saves configs

`show interfaces`: shows interface configuration

## Interfaces
Set Description

`set interfaces ethernet <iface> description <description>`

Set Address

`set interfaces ethernet <iface> address <ip_address/cidr>`

Routing

Set static route

`set protocols static route <source_net_addr> next-hop <DESTINATION_ROUTER>`

Set system name server

`set system name-server <dns_address>` 

## NAT

Add description

`set nat source rule <rule_#> <description>`

Set Outbound Interface

`set nat source rule <rule_#> outbound-interface name <outbound_iface>`

Set Source Network

`set nat source rule 10 source address <source_net/cidr>`

Set Translation

`set nat source rule 10 translation <translation_type>

Translation types
* masquerade - 

## DNS Forwarding
Set Listen Address

`set service dns forwarding listen-address <listen_address>`

Set Network 

`set service dns forwarding allow-from <listening_net>`

Set DNS system

`set service dns forwarding system`

## User Management
Change Password

`set system login user vyos authentication plaintext-password "password"`

## Logging

Get Authorization Events

`set system syslog remote 172.16.50.5 facility authpriv level info`


``
