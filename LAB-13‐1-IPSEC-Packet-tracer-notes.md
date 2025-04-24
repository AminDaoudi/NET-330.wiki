CHAMPLAIN ROUTER

* conf t
* interface fa0/1
* ip address 172.16.84.1 255.255.255.0
* no shutdown
* exit

* interface fa0/0
* ip address 216.93.144.1 255.255.255.0
* no shutdown
* exit

* ip route 0.0.0.0 0.0.0.0 216.93.144.2

VTEL Router:
* conf t
* interface fa0/0
* ip address 216.93.144.2 255.255.255.0
* no shutdown
* exit

* interface fa0/1
* ip address 140.230.18.2 255.255.255.0
* no shutdown
* exit


MIDDLEBURY ROUTER:

* conf t
* interface fa0/0
* ip address 216.93.144.2 255.255.255.0
* no shutdown
* exit

* interface fa0/1
* ip address 140.230.18.2 255.255.255.0
* no shutdown
* exit

Then I tested pings from routers to make sure that works witch they did indeed!

Access List on Champlain Router 

* conf t
* access-list 110 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255

Configure IKE Phase 1 Champlain Router

* conf t
* crypto isakmp policy 10
*  encryption aes 256
*  authentication pre-share
*  group 5
* exit

* crypto isakmp key NET330 address 140.230.18.1


IKE Phase 2 – Configure IPSec Policy on Champlain Router

* crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
* crypto map VPN-MAP 10 ipsec-isakmp
*  description VPN connection to Middlebury
*  set peer 140.230.18.1
*  set transform-set VPN-SET
*  match address 110
* exit

* interface FastEthernet0/0
* crypto map VPN-MAP

Configure Middlebury Router
* conf t
* access-list 120 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255
* crypto isakmp policy 10
*  encryption aes 256
*  authentication pre-share
*  group 5
* exit

* crypto isakmp key NET330 address 216.93.144.1

* crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac

* crypto map VPN-MAP 10 ipsec-isakmp
*  description VPN connection to Champlain
*  set peer 216.93.144.1
*  set transform-set VPN-SET
*  match address 120
* exit

* interface FastEthernet0/0
* crypto map VPN-MAP


Once that was done, I added the correct IP addresses to champlain and middlbury servers and tested ping witch were successful!

