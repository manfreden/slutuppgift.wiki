1.Router GigabitEthernet0/0 ip address 10.10.10.1 och subnet mask 255.255.255.0

2.Koppla routern till switchen och switchen till servrarna

3.En av servrarna ska vara loginserver samt ha DNS

4.Aktivera DHCP på Loginserver, 
default gateway 10.10.10.1 
DNS server 10.10.10.2 
start IP address 10.10.10.0 
subnet mask 255.255.255.0 
max user 255 

5.loginserver IP address 10.10.10.2 och loginserver subnet mask 255.255.255.0

6.En av servrarna ska vara webbserver(vv.se)

7.Webbserver IP 10.10.11.1 och subnet mask 255.255.255.0
