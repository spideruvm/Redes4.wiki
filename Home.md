ena
conf t
ho s1
ena se class
bannner motd @rohibido e acceso a shakas@
no ip domain-lookup
line con 0
pas cisco
login
line vty 0 15
pass cisco
login
exit
int vlan 88
ip add 10.0.88.253 255.255.255.0
no shut
exit
ip default-gateway 10.0.88.254
end
copy run start



ena
conf t
ho s2
ena se class
bannner motd @rohibido e acceso a shakas@
no ip domain-lookup
line con 0
pas cisco
login
line vty 0 15
pass cisco
login
exit
int vlan 88
ip add 10.0.88.252 255.255.255.0
no shut
exit
ip default-gateway 10.0.88.254
end
copy run start


conf t
vlan 2
name ventas
vlan 3
name administracion
vlan 88
name manager
end
wr

conf t
int range fa0/1 - 12
switchport mode access
switchport access vlan 2
int range fa0/13 - 22
switchport mode access
switchport access vlan 3
end
wr
sh vlan

TRUNK

conf t
int range fa0/23 - 24
switchport mode trunk
switchport trunk native vlan 88
switchport trunk allowed vlan 2-3,88
end
wr

router

ena
conf t
ho R1
int fa0/0
no ip add
no shut
int fa0/0.2
encapsulation dot1q 2
ip add 10.0.2.254 255.255.255.0
int fa0/0.3
encapsulation dot1q 3
ip add 10.0.3.254 255.255.255.0
int fa0/0.88
encapsulation dot1q 88 native
ip add 10.0.88.254 255.255.255.0
end
wr

show route







