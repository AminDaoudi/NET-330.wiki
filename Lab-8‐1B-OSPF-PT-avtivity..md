**Border Router: Network 1**


enable

config terminal

hostname Amin-Border-Router1

interface GigabitEthernet 0/0

no shutdown

ip address 10.28.1.1 255.255.255.248

exit

router ospf 1

network 10.28.1.0 0.0.0.7 area 0


**East Router: Network 2**

enable

config terminal

hostname Amin-East-Router2

interface GigabitEthernet 0/0

no shutdown

ip address 10.28.1.21 255.255.255.252

exit

interface GigabitEthernet 0/1

no shutdown

ip address 10.28.20.1 255.255.255.0

router ospf 1

network 10.28.1.20 0.0.0.3 area 0

network 10.28.20.0 0.0.0.255 area 0


**Data Center: Network 3**

enable

config terminal

hostname Amin-DataCenter-Router3

interface GigabitEthernet 0/0

no shutdown

ip address 10.28.1.22 255.255.255.252

exit

interface GigabitEthernet 0/1

no shutdown

ip address 10.28.1.33 255.255.255.252

exit

interface GigabitEthernet 0/2

no shutdown

ip address 10.28.1.2 255.255.255.248

exit

router ospf 1

network 10.28.1.0 0.0.0.7 area 0

network 10.28.1.32 0.0.0.3 area 0

network 10.28.1.20 0.0.0.3 area 0



West Router: Network 4



enable

config terminal

hostname Amin-West-Router4

interface GigabitEthernet 0/0

no shutdown

ip address 10.28.1.34 255.255.255.252

exit

interface GigabitEthernet 0/1

no shutdown

ip address 10.28.40.1 255.255.255.0

exit

router ospf 1

network 10.28.1.32 0.0.0.3 area 0

network 10.28.40.0 0.0.0.255 area 0


