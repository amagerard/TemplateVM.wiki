
### [Almalinux](./Almalinux)  


### Almalinux/TemplateVM  
  
|[1- Installation](./Installation)|[2- Reseaux](./reseaux)|[3- Pare-feu](./pare-feu)|[4- Selinux](./selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./logs)|[6- Certificats](./Certificats)|[7- Mail](./Mail)|[8- PassphraseSSH](./PassphraseSSH)|  
|[9- Sudo](./Sudo)|[10- Gnome-shell](./Gnome-shell)|[11- CloneVM](./CloneVM)|[12- Volume](./Volume)|  


# 4. SELINUX.  
  
## 4.1  Désactivation selinux.  

  
Désactivation  temporaire  `setenforce 0`  « permissive ».  
Activation temporaire  `setenforce 1`   « enforcing ».  
Voir le statut : `getenforce` ou   `sestatus`  


Je vous déconseille la désactivation permanente de selinux.  
`more  /etc/selinux/config`  
`SELINUX=disabled`  
Toujours `SELINUX=enforcing` (**IMPORTANT**).  
```  
Le passage à SELINUX=enforcing après une longue période en statut SELINUX=disabled  
"pourrait crasher" au démarrage  les ouvertures de session de votre machine.  
```  
```  
Le statut de selinux par défaut est "enforcing"  
Je désactive  au démarrage selinux  comme si je faisais setenforce=0.    
Selinux  a le statut « Permissive ».  
Je passe à selinux "enforcing" quand j'ai terminé et validé mes installations.    
```  
Je vous propose cette solution.  
selinux toujours "enforcing" mais "permissive" au démarrage.   
`vi /etc/crontab`  
```vim  
# ajout à la fin  
# passage selinux permissive  
@reboot root setenforce 0  
```  
## 4.2 Activation selinux.  
J'ai terminé et validé toutes mes installations.  
Tous les services sont actifs et aucune erreur de détectée.  
Avant d'activer selinux, j'arrête tous les services et aussi au démarrage.  
`systemctl stop <service>`  
`systemctl disable <service>`   
Passage à selinux  "enforcing"   
`vi /etc/crontab`  

```vim  
# passage selinux enforcing  
#@reboot root setenforce 0  
```  
Vérifier la présence de  setroubleshoot qui vous avertira des erreurs  de selinux et  vous   proposera une ou des  solutions.  
`rpm -qa | grep setroubleshoot`  
`dnf install setroubleshoot`   
redémmarrer le serveur.  
`reboot`  
 
Après démarrage, ouvrir 2  terminaux linux   en root.    
1 terminal linux  avec la visualisation des journaux : `journalctl -f`    
1 terminal linux pour relancer les services.  
Redémarrer un service   
`systemctl enable --now <service>`  
`systemctl status <service>`  
Visualiser les messages de "journalctl -f" et appliquer les solutions pour corriger les erreurs.  Recommencer avec le service suivant.  
## 4.3 Crash session  "enforcing".    
Si cela vous arrive, à partir d'un live cd almalinux, modifier le fichier:    
`vi /ect/selinux/config`   
`SELINUX=disable`, sans le "d" à la fin.   
L'erreur au démarrage forcera selinux à réparer  
et vous aurez accès à l 'administration de votre machine.  
