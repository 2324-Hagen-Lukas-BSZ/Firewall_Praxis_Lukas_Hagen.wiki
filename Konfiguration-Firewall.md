US1:
   1.  Um die Konnektivität von PC-C zu den Router Interfaces zu prüfen folgende Befehle eingeben:\
       `ping 172.16.3.1`\
       `ping 10.2.2.1`\
       `ping 10.2.2.2`\
       `ping 10.1.1.1`\
       `ping 10.1.1.2`\
       `ping 209.165.200.225`
   2.  Um die Version, Lizenz und die Interfaces der ASA zu prüfen den folgenden Befehl eingeben:\
       `show version`
   3.  Um den den privilegierten modus zu betreten folgenden befehl eingeben:\
       `enable`\
       Es findet eine leere password abfrage statt, diese hab ich nicht herauskonfiguriert da dies in einer Späteren User Storie geändert wird

US2:
   1. Um den Host und die domain zu setzen folgende befehle eingeben:\
      `hostname <hostname>`\
      `domain-name <domainname>`
   2. Um das Password für den priviliergten Modus zu ändern folgenden Befehl eingeben:\
      `enable password <password>`
   3. Um das Datum und die Urzeit zu setzen, den folgeden Befehl eingeben:\
      `clock set hh:mm:ss <DAY> <Month(englische Schreibweise)> <Year>`
   4. Um Inside und Outside Interfaces einzustellen, die follgenden Befehle eingeben:\
      `interface vlan 1`\
      `ip address <IP-Addresse> <Subnetzmaske>`\
      `nameif INSIDE`\
      `security-level 100`\
      `exit`\
      `interface vlan 2`\
      `ip address <IP-Addresse> <Subnetzmakse>`\
      `nameif OUTSIDE`\
      `security-level 0`\
      `exit`

US3:
   1. Um die Default route zu konfigurieren, bitte den folgenden Befehl eingben:\
      `route OUTSIDE 0.0.0.0 0.0.0.0 <Gateway Addresse> 1` (1 ist die Distanc metrik)\
   2. Um NAT\PAT für das INSIDE Netzwerk einzurichten, bitte folgende schritte befolgen:\
      `object network INSIDE ` (INSIDE ist der name des Objects)\
      `subnet <Netzaddresse> <Subnet Maske>`\
      `nat (INSIDE,OUTSIDE) dynamic interface`\
      `exit`
   3. Um ICMP zu erlauben, folgende schritte beachten:\
      `class-map icmp_class`\
      `match default-inspection-traffic`\
      `exit`\
      `policy-map icmp_allow`\
      `class icmp_class`\
      `inspect icmp`\
      `exit`

US4:

   1. Um die ASA als DHCP zu nutzne, das folgende konfiguriert:\
      `dhcpd address 192.168.1.10-192.168.1.41 INSIDE`\
      `dhcpd dns 192.168.1.1 interface INSIDE`\
      `dhcpd enable INSIDE`
   2. Für die AAA mit der Localen DB folgendes eingeben:\
      `username admin password <password>`\
      `aaa authentication ssh console LOCAL`
   3. Um den SSH Zugriff einzurichten:\
      `crypto key generate rsa modulus 1024`\
      `ssh 192.168.1.0 255.255.255.0 INSIDE`

US5:
   1. Um die DMZ einzurichten:\
      `interface vlan 3`\
      `ip address <Ip-Addresse> <Subnetmaske>`\
      `no forward interface Vlan1`\
      `nameif DMZ`\
      `security-level 50`\
      `exit`\
      `interface eth0/2`\
      `switchport access vlan 3`\
      `exit`\
      `object network ServerDMZ`\
      `host 192.168.2.3`\
      `nat (DMZ,outside) static 209.165.200.227`\
      `exit`
   2. ACL für zugriff einrichten:\
      `access-list OutsideToDMZ extended permit tcp any host 192.168.2.3 eq www`\
      `access-list OutsideToDMZ extended permit tcp any host 192.168.2.3 eq ftp`\
      `access-list OutsideToDMZ extended permit udp any host 192.168.2.3 eq tftp`\
      `access-group OutsideToDMZ in interface outside`