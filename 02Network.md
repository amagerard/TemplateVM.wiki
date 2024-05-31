  
  
### [Almalinux](./home)  
  
  
### Almalinux/TemplateVM  
  
|[1- Installation](./01Installation)|2- Network|[3- Firewall](./03Firewall)|[4- Selinux](./04Selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./05Logs)|[6- Certificates](./06Certificates)|[7- Mail](./07Mail)|[8- PassphraseSSH](./08PassphraseSSH)|  
|[9- Sudo](./09Sudo)|[10- GnomeShell](./10GnomeShell)|[11- CloneVM](./11CloneVM)|[12- Volume](./12Volume)|  
|[13- Troubleshoot](./13Troubleshooting)||||    
  
  
# 2. Network setup.  
## 2.1  Change the name of the VM.  
Modify or create the following files.  
`vi /etc/hosts`  
```  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
# delete the line '::1         localhost localhost.localdomain localhost6 localhost6.localdomain6'   
# add this line with a # because we are in dhcp    
#<votre IP>  srv1.local.domain srv1  
```  
`vi /etc/hostname`  
```  
srv1  
```  
`vi /etc/sysconfig/network`  
```
# Created by anaconda  
networking=yes  
HOSTNAME=srv1.local.domain  
```  
## 2.2 Rename network interface to eth0 and remove Ipv6.  
Change the line in "/etc/default/grub"  
`vi /etc/default/grub`  
```  
# add the line after « GRUB_CMDLINE_LINUX= »  
GRUB_CMDLINE_LINUX="$GRUB_CMDLINE_LINUX net.ifnames=0 biosdevname=0 ipv6.disable=1"  
```  
Restart grub :  
`grub2-mkconfig -o /boot/grub2/grub.cfg`  
`reboot` 

Another solution if the precedent does not work.  
`grubby --args ipv6.disable=1  --update-kernel DEFAULT`   
`grubby   --update-kernel=ALL --args=net.ifnames=0`   
`reboot`  

## 2.3 configure eth0 with Ifcfgfiles.  
Default is dhcp.  
Create the file “/etc/sysconfig/network-scripts/ifcfg-eth0”.  
`touch /etc/sysconfig/network-scripts/ifcfg-eth0`  
And modify this file as follows:  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
```  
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
Restart the system (`reboot` or `init 6`)  
 
Command to do on the virtual machine and not in ssh.    
Check eth0:  
`ifconfig`  
Test eth0:  
`ifconfig eth0 down`  
`ifconfig eth0 up`  
Restart the NetworkManager service.   
`systemctl restart  NetworkManager`   
`ifconfig` 

 ## 2.4 configure eth0 with keyfiles.  
### 2.4.1 Configuration in DHCP mode.  
Example: device card ethernet is ENS192.  
`nmcli con show`  
`nmcli con delete "ens192"`  
`nmcli con delete "Connexion filaire 1"`  
`nmcli dev connect eth0`  
`nmcli con mod eth0 ipv6.method disabled`  
The result of configuration in DHCP mode is in:  
`more /etc/NetworkManager/system-connections/eth0.nmconnection`  
This file cannot be edited or deleted.  
You have to go through nmcli commands.  
`ip a`  
` resolvectl`  
      
### 2.4.2 Change in static mode.  
Example:  
IP: 192.168.40.50/24  
Gateway: 192.168.40.254  
Name Server: 192.168.90.41  
Search domain: ol26modk.com  
`nmcli con mod eth0 ipv4.method "manual"  ipv4.addresses 192.168.40.50/24`  
`nmcli con mod eth0 ipv4.gateway 192.168.40.254`  
`nmcli con mod eth0 ipv4.dns 192.168.90.41`  
`nmcli con mod eth0 ipv4.dns-search  ol26modk.com`  
 `more /etc/NetworkManager/system-connections/eth0.nmconnection`  
 `ifconfig eth0 0.0.0.0`  
 `systemctl restart NetworkManager`  
 `ip a`  
 To return to DHCP mode.  
`mncli con delete eth0`  
`nmcli dev connect eth0`  
`nmcli con mod eth0 ipv6.method disabled`  
`more /etc/NetworkManager/system-connections/eth0.nmconnection`  
`ip a`  

## 2.5 Migrate ifcfgfiles to keyfiles.      
Only with Almalinux.   
`ls -l /etc/NetworkManager/system-connections` is empty.  
Make a backup before ifcfgfiles (`/etc/sysconfig/network-scripts`).  
`nmcli connection migrate`   
`nmcli -f TYPE,FILENAME,NAME connection`  
`ls -l /etc/NetworkManager/system-connections`  
`nmcli con show`  
## 2.6 The network with Fedora.  
- Only nmcli.  
- Deletion of  ifcfg-XXX.  
- Add systemd-resolved.  
  
If Almalinux will change its network configuration for Fedora.  
The DNS configuration will be.  
`more /etc/resolv.conf`  
``` 
nameserver 127.0.0.1:53 
```  
The solution to add your DNS server that listens to Port 53.  
`rm -rf /etc/resolv.conf`  
`systemctl mask systemd-resolved`  
`systemctl disable systemctl-resolved`  
`systemctl stop systemd-resolved`   
`vi /etc/NetworkManager/NetworkManager.conf`   
Add this line in [main].  
```  
dns=default  
``` 
`systemctl restart  NetworkManager`  
`more /etc/resolv.conf`  
```  
nameserver <your DNS>
``` 


   


