# What is BGP routing?

BGP (Border Gateway Protocol) is a routing protocol used to exchange routing information between different networks, known as autonomous systems (AS). It is the protocol that makes the internet work by helping routers decide the best paths for data to travel across large networks. BGP is often used by internet service providers (ISPs) and large organizations to manage how data enters and leaves their networks. It’s designed to handle complex routing decisions and ensure reliable communication between different parts of the internet.

BGP configurations in packet tracer:
You will see them in the commands below.

# CONFIGURATIONS:

**Vermont-ISP**

Enable

configure terminal

interface FastEthernet 0/0

ip address 192.168.1.1 255.255.255.252            (/30)

no shutdown

interface FastEthernet 0/1

ip address 192.168.2.1 255.255.255.252

no shutdown

router bgp 1010

neighbor 192.168.2.2 remote-as 3033

neighbor 192.168.1.2 remote-as 2054

network 192.168.1.0 mask 255.255.255.252

**BTV-Router**

configure terminal

interface serial 0/1/0

ip address 172.16.0.1 255.255.255.252

interface Fastethernet 0/1

ip address 192.168.2.2 255.255.255.252

no shut

interface fastethernet 0/0

ip address 172.16.10.1 255.255.255.0

no shut

router ospf 1 default-information originate

network 172.16.0.0 0.0.0.3 area 0

network 172.16.10.0 0.0.0.255 area 0

ip route 0.0.0.0 0.0.0.0 192.168.2.1

router bgp 3033

neighbor 192.168.2.1 remote-as 1010

redistribution ospf 1

network 192.168.2.0 255.255.255.252


**Partner Router**

interface fastethernet 0/0

ip address 192.168.3.2 255.255.255.252

no shutdown

interface ethernet 0/1

ip address 10.15.6.1 255.255.255.0

no shutdown 

router bgp 34908

neighbor 192.168.3.1 remote-as 2054

network 10.15.6.0 mask 255.255.255.0

**Customer router**

interface fastethernet 0/0

ip address 10.200.24.1 255.255.255.0

no shutdown

interface serial 0/1/0

ip address 192.268.4.2 255.255.255.252

no shutdown

router bgp 5132

neighbor 192.168.4.1 remote-as 2054

network 10.200.24.0 mask 255.255.255.0

**Burlington Vermont Router**

interface FastEthernet 0/1

ip address 192.168.2.2 255.255.255.252

no shutdown

interface FastEthernet 0/0

ip address 172.16.10.1 255.255.255.0

no shutdown

interface Serial 0/1/0

ip address 172.16.0.1 255.255.255.252

no shutdown

router ospf 1

default-information originate

network 172.16.10.0 0.0.0.255 area 0

network 172.16.0.0 0.0.0.3 area 0

ip route 0.0.0.0 0.0.0.0 192.168.2.1

router bgp 3033

neighbor 192.168.2.1 remote-as 1010

redistribute ospf 1

network 192.168.2.0 mask 255.255.255.252

**Burlington multy layer switch**

ip address 172.16.10.2 255.255.255.0

interface range FastEthernet 0/2

switchport access vlan 5

interface range FastEthernet 0/6

switchport access vlan 6

interface range FastEthernet 0/1

switchport access vlan 10

router ospf 1

network 172.16.5.0 0.0.0.255 area 0

network 172.16.6.0 0.0.0.255 area 0

network 172.16.10.0 0.0.0.255 area 0
