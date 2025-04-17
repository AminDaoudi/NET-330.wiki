# ## CC-R Router

* configure terminal
* Enable IPv6 routing:

* ipv6 unicast-routing
* Assign a general prefix:


* ipv6 general-prefix champ-pre 2620:E4:C000::/64
* Configure Fa0/1 with the prefix:


* interface fastethernet0/1
* ipv6 address champ-pre ::1/64
* no shutdown
* (Optional) Enable RIP (you’ll fully finish this in Step VI, but you can do it now if you'd like):


* ipv6 rip 1 enable
* Exit and save:

* exit

# ## MC Router
* configure terminal
* ipv6 unicast-routing
* ipv6 general-prefix midd-pre 2001:1890:139D::/64
* interface fastethernet0/1
* ipv6 address midd-pre ::1/64
* no shutdown
* ipv6 rip 1 enable
* exit
# ## VTEL Router
* enable
* configure terminal
* ipv6 unicast-routing


On each router (CC-R, MC-R, VTEL-R), run:
bash
Copy
Edit
conf t
ipv6 router rip 1
exit

## Then for each interface participating in routing (i.e. all Fa0/0 and Fa0/1):


* interface fastethernet0/0
* ipv6 rip 1 enable
* exit
* interface fastethernet0/1
* ipv6 rip 1 enable
* exit
