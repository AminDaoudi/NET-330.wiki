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