1. Rename the DHCP Server

enable
configure terminal
hostname DHCP-01

2.) Enable DHCP Service

Click on the server ---> Service ---> DHCP  then enable DHCP

Then start adding IP addresses with the last octet being 100.

Each vlan pool must define defaulkt gateway, subnet mask, IP range

EXAMPLE:
ip dhcp pool FacStaff vlan 100
network 192.168.100.0 255.255.255.0
default-router 192.168.100.1
dns-server 0.0.0.0
lease 7

VLAN 110
ip dhcp pool Student
network 192.168.110.0 255.255.255.0
default-router 192.168.110.1
dns-server 0.0.0.0
lease 7
and then for 130 and 140 vlans. Then configure the VLAN interface on East-Core-switch and basically start making a dhcp server so all devices automatically get assigned ip addresses and subnet masks.