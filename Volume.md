# 12. volume logique.  
`vgdisplay` affiche l'espace disponible sur le groupe de volume logique.  
`vgdisplay`  
```vim  
Alloc PE / Size       5120 / 20.00 GiB  
Free  PE / Size       3882 / 15.16 GiB  
```  
Vous avez 15.16G de disponible pour les volumes logiques.  
Exemple :  
`/dev/vgl0/var`  a besoin de +4G.  
`lvextend -L+4G /dev/vgl0/var`  
`resize2fs /dev/vgl0/var`  
Actualisation de l 'espace disponible du groupe de volume logique.  
`vgdisplay`  
```vim  
Alloc PE / Size       6144 / 24.00 GiB  
Free  PE / Size       2858 / 11.16 GiB  
```  
Il vous reste 11.16G de disponible.  
