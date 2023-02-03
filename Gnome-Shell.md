### [Almalinux](./Almalinux)  


### Almalinux/TemplateVM  
  
|[1- Installation](./Installation)|[2- Reseaux](./reseaux)|[3- Pare-feu](./pare-feu)|[4- Selinux](./selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./logs)|[6- Certificats](./Certificats)|[7- Mail](./Mail)|[8- PassphraseSSH](./PassphraseSSH)|  
|[9- Sudo](./Sudo)|[10- Gnome-shell](./Gnome-shell)|[11- CloneVM](./CloneVM)|[12- Volume](./Volume)|  

  
# 10.Gnome-shell.  
## 10.1 Information.  
Ce n’est pas conseillé d’installer gnome-shell mais c’est bien utile  
pour faire la configuration du serveur surtout si c’est la première fois.  
## 10.2 Installation.  
Lister les groupes.   
`dnf group list`  
Installation de gnome-shell.  
`dnf groupinstall "Server with GUI"`  
Information:  
Desinstallation de gnome-shell  
`dnf groupremove  "Server with GUI"`  
## 10.3 Désinstaller firewalld.  
L'installation de gnome réinstall firewalld.  
`dnf remove firewalld`  
## 10.4 Améliorer l ‘affichage gnome-shell.  
### 10.4.1  Afficher   les boutons haut  des fenêtres pour gnome-shell.  
`dnf install gnome-tweak-tool`  
### 10.4.2  Affichage en francais.  
Trouver l’icone `settings`.     
`Region & language`  
### 10.4.3  Raccoucis "applications" et "emplacements".  
- Aller dans "logiciel", " travailler"»  et installer  "extension".  
- Aller dans  "Accessoires"» et  "extension" et faire les modifications.  
### 10.4.4 Boutons "réduire" et "agrandir".  
-  Aller dans « Utilitaires » « Ajustement » « Barre de titre et fenêtres »  
-  Activer les 2 boutons de la barre de titre.  
## 10.5  Activer l'interface graphique au démarrage.  
`systemctl set-default graphical.target`  
## 10.6 Ajout des  logiciels utiles.  
`dnf install chromium thunderbird`  
## 10.7  Extensions  pour les navigateurs.  
- cookie auto delete  
- I dont care about cookies  
- Popupoff  
- privacy badger  
- Ublock origin  
- S3.traducteur  
## 10.8 Revenir au démarrage sans interface graphique.  
`systemctl set-default multi-user.target`  
