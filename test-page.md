## TemplateVM
### 1-Installation almalinux9  
####  1-1 Pré-requis  

- Maitrise de la gestion des paquets RedHat.  
- VMware vSphere Hypervisor 7u3 ou Vmplayer.  
- Iso : AlmaLinux-9-latest-x86_64-minimal.iso (nov 2022)  
- Version du SE invité : Red HAT 9 entreprise 64b  
- Paramètre boot : EFI  
- Nom : TemplateVM  
- Disque dynamique de 40G  
- Ram : 4G  
  

#### 1-2  partitionnement du disque  
- Choisir partionnement personnalisé.  
- Commencer le partitionnement du haut vers le bas du tableau.  
- Choisir pour le type LVM :LVM (IMPORTANT).  
- Modifier le groupe volume almalinux en vgl0 - statégie de taille automatique.  
- Pour terminer avec "/home", modifier la stratégie de taille de vgl0 pour la plus  grande que possible.  
- Cliquer sur « Fait » pour terminer.  

|Point de montage|Capacité|Type|Système|groupe |etiquette|nom|
|:---:|:---:|:---:|:---:|:---:|:--:|:---|
|/boot/efi|250M|Standard|efi system||boot-efi|
|/boot|600M|Standard|Ext4||boot|
|swap|4G|Standard|swap||swap|
|/|10G|LVM|EXT4|vgl0|root|root
|/usr/local|2G|LVM|EXT4|vgl0|usrlocal|usrlocal
|/opt|2G|LVM|EXT4|vgl0|opt|opt
|/var|2G|LVM|EXT4|vgl0|var|var
|/var/log|2G|LVM|EXT4|vgl0|varlog|varlog
|/home|2G|LVM|EXT4|vgl0|home|home

## <a name="ufwparefeu" /> 2. Configuration réseau 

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
































































































