# 9. Sudo root.  
## 9.1 principe.  
L'utilisateur `<username>` ne connait  pas le mot de passe root.  
Le mot de passe root se trouve dans un coffre fort.  
## 9.2 Installation.  
`dnf install sudo`  
L’utilisateur ne doit pas être dans le group wheel —> `cat /etc/group| grep wheel`.  
Ouvrir visudo.  
`visudo`  
Ajouter ou modifier.  
```vim  
## User Aliases  
User_Alias   SUPER_ROOT = <username>  
#  
#  
## Allow root to run any commands anywhere  
SUPER_ROOT  ALL=(ALL)NOPASSWD:     ALL  
```  
L'utilisateur <username>  n'a plus besoin du mot de passe root.  
Il tapera  `sudo su` pour être root.  
  
