
[Almalinux ](/Almalinux/)
# <a name="procedure"> </a>  Procédure de configuration du serveur  

## 1. Installation almalinux9.  
### 1.1 Pré-requis.  
- Maitrise de la gestion des paquets RedHat.  
- VMware vSphere Hypervisor 7u3 ou Vmplayer.  
- Iso : AlmaLinux-9-latest-x86_64-minimal.iso (nov 2022).  
- Version du SE invité : Red HAT 9 entreprise 64b.  
- Paramètre boot : EFI.  
  
Nom : **TemplateVM**.  
Disque dynamique de 40G.  
Ram : 4G.  
### 1.2 Partitionnement du disque.  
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
|/var|2G|LVM|EXT4|vgl0|var|var|  
|/var/log|2G|LVM|EXT4|vgl0|varlog|varlog|  
|/home|2G|LVM|EXT4|vgl0|home|home|  
### 1-3 Créer un   utilisateur.  
L'utilisateur n’est pas un administrateur.  
###  1-4 Premier démarrage  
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
```

Vous n'avez que 15G de disponible pour augmenter vos volumes logiques.
