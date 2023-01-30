 ## page de test

 Iso : AlmaLinux-9-latest-x86_64-minimal.iso (nov 2022) \
 Version du SE invité : Red HAT 9 entreprise 64b \
 Paramètre boot : EFI \
 Nom: TemplateVM \
 Disque dynamique de 40Giga \
 Ram : 4Giga


 Choisir partionnement personnalisé. \
 Commencer le partitionnement du haut vers le bas du tableau \
 Modifier le nom du groupe de volumes logiques pour vgl0. 



| Point de montage | Capacite |Type| Systeme | groupe | etiquette | nom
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

| Point de montage | capacité | Type | Système | Groupe | Etiquette | Nom
| --- | --- | --- | --- | --- | --- | --- |









































































































