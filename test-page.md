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







































































































