### [Almalinux](/Almalinux/Almalinux)  
### Almalinux/TemplateVM  
  
|1- Installation|[2- Réseau](/Almalinux/procedure/reseau)|[3- Pare-feu](/Almalinux/procedure/pare-feu)|[4- Selinux](/Almalinux/procedure/selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](/Almalinux/procedure/logs)|[6- Certificat](/Almalinux/procedure/Certificat)|[7- Mail](/Almalinux/procedure/Mail)|[8- PassphraseSSH](/Almalinux/procedure/PassphraseSSH)|  
|[9- Sudo](/Almalinux/procedure/Sudo)|[10- Gnome-shell](/Almalinux/procedure/Gnome-shell)|[11- CloneVM](/Almalinux/procedure/CloneVM)|[12- Volume](/Almalinux/procedure/Volume)|  
  
# 1. Installation Almalinux9.  
## 1.1 Pré-requis.  
- Maitrise de la gestion des paquets RedHat.  
- VMware vSphere Hypervisor.  
- Iso : Almalinux-9-latest-x86_64-minimal (nov 2022).  
- Version du SE invité : Red HAT 9 entreprise 64b.  
- Paramètre boot : EFI.  
  
Nom : **TemplateVM**.  
Disque dynamique de 40G.  
Ram : 4G.  
## 1.2 Partitionnement du disque.  
- Choisir partionnement personnalisé.  
- Commencer le partitionnement du haut vers le bas du tableau.  
- Choisir pour le type LVM :LVM (**IMPORTANT**).  
- Modifier le groupe volume almalinux en vgl0 - statégie de taille automatique.  
- Pour terminer avec "/home", modifier la stratégie de taille de vgl0 pour la plus  grande que possible.  
- Cliquer sur « Fait » pour terminer.  
  
| Point de montage|Capacité|Type|Système|groupe |etiquette|nom|    
|---|---|---|---|---|---|---|    
|/boot/efi|250M|standard|efi system||boot-efi||    
|/boot|600M|standard|Ext4||boot||    
|swap|4G|standard|swap||swap||  
|/|10G|LVM|EXT4|vgl0|root|root|  
|/usr/local|2G|LVM|EXT4|vgl0|usrlocal|usrlocal|  
|/opt|2G|LVM|EXT4|vgl0|opt|opt|  
/var|2G|LVM|EXT4|vgl0|var|var|  
|/var/log|2G|LVM|EXT4|vgl0|varlog|varlog|  
|/home|2G|LVM|EXT4|vgl0|home|home|  
  
## 1.3 Créer un   utilisateur.  
L'utilisateur n’est pas un administrateur.  
##  1.4 Premier démarrage  
 Vous devez obtenir ce qui est affiché ci-dessous.  
Si ce n 'est pas bon, il faudra recommencer l'installation.  
```erlang  
pvdisplay  
 --- Physical volume ---  
  PV Name               /dev/sda4  
  VG Name               vgl0  
  PV Size               <35.17 GiB / not usable 4.00 MiB  
  Allocatable           yes   
  
vgdisplay vgl0  
 Alloc PE / Size       5120 / 20.00 GiB  
 Free  PE / Size      3882 / 15.16 GiB  
  
Vous n'avez que 15G de disponible pour augmenter vos volumes logiques.  
```  
## 1.5  Configuration almalinux9.  
### 1.5.1 Installation des paquets par défaut.  
Il n'y a pas de sudo. Vous êtes root.  
`dnf config-manager --set-enabled crb`  
`dnf install epel-release`  
`dnf update`  
`dnf install net-tools nmap telnet vim bind-utils rsyslog-logrotate pinentry`  
### 1.5.2 Supprimer les messages de la console.  
`dmesg –D`   pas de messages sur la console.  
`dmesg –E`  messages sur la console.  
Supprimer au démarrage les messages sur la console.  
```  
Astuce :  
Avec « vi »  si vous devez modifier une ligne, faites une copie de cette ligne et mettre un « # » devant.  
La commande est pour copie « YY » et coller « P ».  
```  
`vi /etc/sysctl.conf`  
```css  
#ajouter la ligne  
kernel.printk = 2 4 1 7  
```  
Activer de suite `sysctl -p` sinon `reboot`.  
  
### 1.5.3 Autoriser l‘accès SSH.  
`vi  /etc/ssh/sshd_config`  
```css  
# ajouter ou modifier  
#interdire root  
PermitRootLogin no  
#autoriser uniquement que pour vous  
AllowUsers username  
```  
`systemctl restart sshd`  
### 1.5.4 Configuration du Client NTP.  
`vi /etc/chrony.conf`  
```css  
#Changer la ligne pool  2.almalinux.pool.ntp.org    iburst  par:  
pool   fr.pool.ntp.org    iburst  
#ajouter à la fin:  
#listen only host  
allow 127.0.0.0/8  
```  
`systemctl restart  chronyd`  
 ### 1.5.4.1  Vérifier le Time Zone.  
`timedatectl`  
Exemple: Changer de Time Zone  
`timedatectl list-timezones`   
`timedatectl set-timezone Australia/Sydney`  
  
  
  
