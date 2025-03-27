MTL

# Assign Interfaces 

enable 
conf t
interface FastEthernet 0/0
ip address 172.16.20.1 255.255.255.0
no shut
exit 

interface Serial 0/1/0
ip address 172.16.0.2 255.255.255.252
no shut
exit


router ospf 1 
network 172.16.20.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0


# Assign Interface

enable
conf t
interface FastEthernet 0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
exit

interface Serial 0/1/0 
ip address 172.16.0.1 255.255.255.252
no shut


router ospf 1
network 172.16.10.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0



# Configuring VLANS

enable 
conf t
vlan 5
name BTV-users
exit

vlan 6
name BTV-DC

vlan 10
name BTV-Gateway

interface vlan 8
no shutdown
ip address 172.16.5.1 255.255.255.0

interface vlan 9
no shutdown
ip address 172.16.6.1 255.255.255.0

interface vlan 10
no shutdown
ip address 172.16.10.2 255.255.255.0



interface range FastEthernet 0/2
switchport access vlan 8

interface range FastEthernet 0/6
switchport access vlan 9

interface range FastEthernet 0/1
switchport access vlan 10


router ospf 1 
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0
