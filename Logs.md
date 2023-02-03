### [Almalinux](./Almalinux)  


### Almalinux/TemplateVM  
  
|[1- Installation](./Installation)|[2- Reseaux](./reseaux)|[3- Pare-feu](./pare-feu)|[4- Selinux](./selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./logs)|[6- Certificats](./Certificats)|[7- Mail](./Mail)|[8- PassphraseSSH](./PassphraseSSH)|  
|[9- Sudo](./Sudo)|[10- Gnome-shell](./Gnome-shell)|[11- CloneVM](./CloneVM)|[12- Volume](./Volume)|  

  
# 5. Configurer rsyslog.  
`systemctl status rsyslog`  
Je vous propose en exemple de  créer un fichier pour conserver  
les messages du  parefeu UFW.  
Activer les logs pour « ufw »:  
`ufw logging on`  
ou  
`ufw logging medium`  
Voir le status des logs ufw.  
`ufw status verbose`  
Vous visualiser les messages de UFW : `journalctl –f`  
Configurer rsyslog.conf.  
`vi /etc/rsyslog.conf`  
```vim  
#Ajouter une ligne :  
:msg, contains, "UFW"              /var/log/ufw.log  
```  
Ensuite redémarrer rsyslog.  
`systemctl restart rsyslog`  
Lancer la commande `telnet 8.8.8.8  53` pour générer des logs.  
Visualiser les logs de « ufw ».  
`tail –f /var/log/ufw.log`  
  
# 6. Archivages des logs.  
Ces fichiers ont tendance à prendre beaucoup de place sur l’espace libre de votre partition.  
Je vous propose en exemple la  rotation des logs  sur /var/log/ufw.log.  
L’achivage est géré par « logrotate ».  
`vi /etc/logrotate.d/rsyslog`  
```  
#Ajouter la ligne  après les /var/log/....  
/var/log/ufw.log  
```  
Pas besoin de relancer un service, c’est une tâche planifiée.  
Tester la rotation des logs:  
`logrotate /etc/logrotate.d/rsyslog --verbose --force`  
Visualiser l‘heure de la rotation des logs pour pour /var/log/ufw.log  
`cat /var/lib/logrotate/logrotate.status`  
  
