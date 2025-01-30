Tech Journal Entry for Lab 2-1 Subnet Design

Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in



Commands to create VLANS on switch

**Vlans on All switches:**
configure terminal
vlan 100
name FacStaff
vlan 110
name Student
vlan 130
name Lab1
vlan 140
name Lab2
exit

**2. Assign VLANs to Ports on Edge Switches**
East-Edge-01 & West-Edge-01

configure terminal
interface range FastEthernet 0/4-12
switchport mode access
switchport access vlan 100
exit

interface range FastEthernet 0/13-20
switchport mode access
switchport access vlan 110
exit

**3. Configure Trunk Ports on Edge Switches**
configure terminal
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
exit

VLAN Verification: 
show vlan brief
show interfaces trunk
show ip interface brief