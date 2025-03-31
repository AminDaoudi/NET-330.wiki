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


