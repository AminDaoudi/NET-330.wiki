#  BTV Router

* * Configure Terminal
* * interface fastethernet 0/0
* ip address 172.16.10.1 255.255.255.0
* no shut

* interface Serial 0/1/0
* ip address 172.16.0.1 255.255.255.252
* no shut

* router ospf 1
* default-information originate
* network 172.16.10.0 0.0.0.255 AREA 0
* network 172.16.0.0 0.0.0.3 area 0

* DONE