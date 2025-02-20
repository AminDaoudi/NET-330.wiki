Commands on West-MLS/ALL MLS SWITCHES.

Enable
Configure Terminal

Hostname West-MLS

IP routing

Vlan 100

Name West-Clinic

Exit

Vlan 110

Name West-Admin

Exit

Interface vlan 100

Ip address 192.168.10.1

No shutdown

Interface vlan 110

Ip address 192.168.11.1

No shutdown

Exit


Interface gigabitEthernet1/0/1

Switchport mode trunk

No shutdown

Exit

Interface gigabitEthernet1/0/2

Switchport mode trunk

No shutdown

Exit

Exit

Exit

Write memory



FOR NORTH SWITCH:

Enable

Configure terminal

Hostname north-west-wing-sw

Vlan 100

Exit

Vlan 110


Exit

Interface fastethernet 0/2

Switchport mode access

Switchport access vlan 100

Exit

Interface fastethernet 0/1

Switchport mode trunk

No shutdown

Exit

Exit

Exit

Write memory.



^^^^^^^^^^^^^^^^^ = Basically the same for South Switch.





Any troubleshooting/issues you ran into and how they resolved

Can add to Tech Journal



There wasn't much issues, But what made it easier for me was focusing on one network at a time instead 
of doing it all at once and testing all at once. I made some basic configuration mistakes but all 
issues were resolved and successful pings occurred.


