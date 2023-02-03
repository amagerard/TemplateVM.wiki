### [Almalinux](/Almalinux/Almalinux)  
### Almalinux/TemplateVM  

|[1- Installation](/Almalinux/procedure/installation)|2- Réseau|[3- Pare-feu](/Almalinux/procedure/pare-feu)|[4- Selinux](/Almalinux/procedure/selinux)|  
|:---|:---|:---|:---| 
|[5- Logs](/Almalinux/procedure/logs)|[6- Certificat](/Almalinux/procedure/Certificat)|[7- Mail](/Almalinux/procedure/Mail)|[8- PassphraseSSH](/Almalinux/procedure/PassphraseSSH)|  
|[9- Sudo](/Almalinux/procedure/Sudo)|[10- Gnome-shell](/Almalinux/procedure/Gnome-shell)|[11- CloneVM](/Almalinux/procedure/CloneVM)|[12- Volume](/Almalinux/procedure/Volume)|  
  
  
  
  
# 2 configuration  réseau.  
## 2.1 changer le nom de la VM.  
Modifier ou créer les fichiers suivants.  
`vi /etc/hosts`  
```css  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
# Ligne en attente car nous sommes en dhcp  
#<votre IP>  srv1.local.domain srv1  
```  
`vi /etc/hostname`  
```css  
srv1  
```  
`vi /etc/sysconfig/network`  
```css  
# Created by anaconda  
networking=yes  
HOSTNAME=srv1.local.domain  
```  
## 2.2 Renommer l’interface réseau en eth0 et supprimer l‘ Ipv6.  
Changer la  ligne dans « /etc/default/grub »  
`vi /etc/default/grub`  
```css  
# ajouter la ligne après « GRUB_CMDLINE_LINUX= »  
GRUB_CMDLINE_LINUX="$GRUB_CMDLINE_LINUX net.ifnames=0 biosdevname=0 ipv6.disable=1"  
```  
Relancer grub :  
`grub2-mkconfig -o /boot/grub2/grub.cfg`  
`reboot`  
## 2.3 configuration de eth0  
Par défaut, c'est dhcp.  
Créer le fichier « /etc/sysconfig/network-scripts/ifcfg-eth0 »  
`touch /etc/sysconfig/network-scripts/ifcfg-eth0`  
Et modifier ce fichier comme ci-après :  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
```css  
## config ethernet card    
NAME=eth0  
DEVICE=eth0  
HWADDR="00:0C:29:F7:26:15"  # Mettre votre Addr Mac  
ONBOOT="yes"  
#  
### mode dhcp ###  
BOOTPROTO="dhcp"  
#  
### mode static ###  
#BOOTPROTO="none"  
#IPADDR=192.168.1.125  
#Prefix = cidr as netmask  
#PREFIX=24  
#GATEWAY=192.168.1.1  
#  
###  DNS ###  
#DNS1=1.1.1.1  
#DNS2=8.8.8.8  
#DOMAIN="myhome.fr"  
```  
Redémarrer le système (`reboot` ou `init 6`)  
Vérifier eth0:  
`ifconfig`  
Test eth0:  
`ifconfig eth0 0.0.0.0`  
`ifconfig`  
Redémarrage du service NetworkManager  
`systemctl restart  NetworkManager`  
`ifconfig`  
  
  