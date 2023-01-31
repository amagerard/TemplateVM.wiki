 ## page de test

 Iso : AlmaLinux-9-latest-x86_64-minimal.iso (nov 2022) \
 Version du SE invité : Red HAT 9 entreprise 64b \
 Paramètre boot : EFI \
 Nom: TemplateVM \
 Disque dynamique de 40G \
 Ram : 4G


 Choisir partionnement personnalisé. \
 Commencer le partitionnement du haut vers le bas du tableau. \
 Modifier le nom du groupe de volumes logiques pour vgl0. 



| Point de montage | Capacité |Type| Système | groupe | étiquette | nom
| --- | --- | --- |--- | ---- | --- | --- |
| /boot/efi | 250M| Standard| efi system| | boot-efi|  
| /boot | 600M | Standard | Ext4 | | boot|  
| swap | 4G | Standard | swap| | swap |  
| / | 10G | LVM | EXT4 | vgl0 | root | root 
| /usr/local | 2G | LVM | EXT4 | vgl0 | usrlocal | usrlocal
| /opt | 2G | LVM | EXT4 | vgl0 | opt | opt 
| /var | 2G | LVM | EXT4 | vgl0 | var| var 
| /var/log | 2G | LVM | EXT4 | vgl0 | varlog | varlog 
| /home | 2G | LVM | EXT4 | vgl0 | home | home 


Choisir pour le type LVM :LVM (**IMPORTANT**). \
Modifier le groupe volume almalinux en vgl0 - statégie de taille automatique.\
Pour terminer avec "/home", modifier la stratégie de taille de vgl0 pour la plus grande que possible.\
Cliquer sur « Fait » pour terminer.\
L'utilisateur n’est pas un administrateur.

Vérification des partitions. \
Vous devez obtenir ce qui est affiché ci-dessous.
 
`pvdisplay` \
 --- Physical volume --- \
  PV Name               /dev/sda4 \
  VG Name               vgl0 \
  PV Size               <35.17 GiB / not usable 4.00 MiB \
  Allocatable           yes  
 
`vgdisplay vgl0` \
 Alloc PE / Size       5120 / 20.00 GiB \
 Free  PE / Size      3882 / 15.16 GiB 

Vous n'avez que 15G de disponible pour augmenter vos volumes logiques.
## page 2 test

Installation :   \
dnf config-manager --set-enabled crb  \
dnf install epel-release  \
dnf update  \
dnf install net-tools nmap telnet vim bind-utils rsyslog-logrotate pinentry  \
Astuce :  \
Avec « vi »  si vous devez modifier une ligne, faites une copie de cette ligne et mettre un « # » devant. La commande est « YY » et « P ».  \
Supprimer les messages de la console.  \
dmesg –D   pas de messages sur la console  \
dmesg –E  messages sur la consoles  \
Supprimer au démarrage les messages sur la console.  \
vi /etc/sysctl.conf  \
Ajouter la ligne  \
kernel.printk = 2 4 1 7  \
Activer de suit  \
sysctl -p  \
  \
Autoriser  l‘accès SSH uniquement à votre username  \
vi  /etc/ssh/sshd_config  \
PermitRootLogin  no  \
AllowUsers username   \
systemctl restart sshd   \



































































































