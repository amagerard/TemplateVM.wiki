### [Almalinux](./Almalinux)  


### Almalinux/TemplateVM  
  
|[1- Installation](./Installation)|[2- Reseaux](./reseaux)|[3- Pare-feu](./pare-feu)|[4- Selinux](./selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./logs)|[6- Certificats](./Certificats)|[7- Mail](./Mail)|[8- PassphraseSSH](./PassphraseSSH)|  
|[9- Sudo](./Sudo)|[10- Gnome-shell](./Gnome-shell)|[11- CloneVM](./CloneVM)|[12- Volume](./Volume)|  



# 3. Configuration du pare-feu.    
## 3.1 Supprimer  firewalld.  
`dnf remove firewalld`   
`dnf remove firewall-config`  
## 3.2 Installer  ufw.  
`dnf install ufw`  
`ufw enable`     -> se lance au démarrage.  
`ufw status verbose` -> visualisation des règles.  
`ufw reload` -> recharge les règles.  
`ufw disable` --> arrêt ufw.  
## 3.3  Avant de commencer:  
### 3.3.1 Ajouter les règles icmp en OUT après FORWARD.  
`vi /etc/ufw/before.rules`  
```vim  
#ok icmp code for OUTPUT  
-A ufw-before-output -p icmp --icmp-type destination-unreachable -j ACCEPT  
-A ufw-before-output -p icmp --icmp-type time-exceeded -j ACCEPT  
-A ufw-before-output -p icmp --icmp-type parameter-problem -j ACCEPT  
-A ufw-before-output -p icmp --icmp-type echo-request -j ACCEPT  
```  
### 3.3.2 Ajouter les règles icmp en IN.  
Attention il n ‘y a pas de règle en IN  pour bloquer le ping.  
`vi /etc/ufw/before.rules`  
Localiser les codes "ok icmp pour la section INPUT".  
"-A ufw-before-input -p icmp --icmp-type echo-request -j ACCEPT"  
et ajouter à la ligne suivante.  
`-A ufw-before-input -p icmp --icmp-type echo-request -j DROP`  
Nous avons  2 lignes:  
```vim  
#-A ufw-before-input -p icmp --icmp-type echo-request -j ACCEPT  
-A ufw-before-input -p icmp --icmp-type echo-request -j DROP  
# Pour activer le ping il faut faire l'inverse.  
```  
### 3.3.3 Ajouter des  services avec ufw.  
`vi /etc/ufw/applications.d/ufw-custom`  
```vim  
[DHCP]  
title=dhcp  
description=Dynamic Host Configuration Protocol (DHCP) via IPv4  
ports=67,68/udp  
[IMAP TLS]  
title=Mail server (IMAP) TLS  
description=Mail server (IMAP) TLS  
ports=143/tcp  
  
[IMAP SSL]  
title=Secure mail server (IMAPS) SSL  
description=Secure mail server (IMAPS) SSL  
ports=993/tcp  
  
[SMTP SSL]  
title=Mail server (SMTP) SSL  
description=Mail server (SMTP) SSL  
ports=465/tcp  
  
[SMTP TLS]  
title=Mail server (SMTP) TLS  
description=Mail server (SMTP) TLS  
ports=587/tcp  
  
[NTP2]  
title=NTP2  
description=Network Time Protocol  
ports=123/udp  
```  
Pour vous aider à créer d'autres services.  
https://github.com/ageis/ufw-application-profiles/tree/master/applications.d  
## 3.4 Nettoyage des règles iptables existantes.  
Flush All Iptables Chains/Firewall rules.  
`iptables -F`  
Delete all Iptables Chains.  
`iptables -X`  
Flush all counters.  
`iptables -Z`  
Flush  delete all nat and  mangle.  
```  
iptables -t nat -F  
iptables -t nat -X  
iptables -t mangle -F  
iptables -t mangle -X  
iptables -t raw -F  
iptables -t raw -X  
```  
Règles iptables pour ouvrir tous les ports.  
```  
iptables -P INPUT ACCEPT  
iptables -P FORWARD ACCEPT  
iptables -P OUTPUT ACCEPT  
```  
Voir les règles avec « iptables ».  
`iptables -L -n -v`  
## 3.5 Nettoyage des règles par défaut de ufw.  
Supprimer toutes les règles ufw déjà existantes.  
`ufw status numbered`  
`ufw delete [n]`  
Si toutes les suppressions des règles ont bien été faites.  
`ufw status numbered`  réponse : RIEN  
`ufw status verbose`   réponse : RIEN  
## 3.6 Ajout  des règles du pare-feu ufw.  
On interdit tout par défaut (deny)  et après on ouvre ce qui est autorisé.  
Deny par défaut pour toutes les règles IN  et OUT.  
`ufw default deny outgoing`  
`ufw default deny incoming`  
`ufw disable && ufw enable && ufw status verbose`  
Mettre en place nos règles par défaut.  
Autoriser  le ssh de votre serveur uniquement à un pool d'IP.  
`ufw allow from <votre subnet>/<CIDR> to any port 22`  
Autorisé en sortie de votre serveur HTTP, HTTPs ,DNS,NTP  
`ufw allow OUT ‘WWW Full’`  
`ufw allow OUT DNS`  
`ufw allow OUT ntp`  
`ufw allow OUT SMTP`  
```  
information:  
Une règle bi-directionnelle.  
Exemple pour 'SMTP TLS'  
ufw allow 'SMTP TLS'  
ufw allow OUT 'SMTP TLS'  
Bien faire attention que les règles en OUT sont bien prises en compte.  
587/tcp (SMTP TLS)         ALLOW IN    Anywhere  
587/tcp (SMTP TLS)         ALLOW OUT   Anywhere  
```  
## 3.7 Lancer ufw au démarrage.  
(voir /etc/ufw/ufw.conf).  
`ufw enable`  (ce n'est pas toujours vraie au démarrage).  
Pour forcer ufw au statut "actif" à chaque démarrage de la machine.  
`vi /etc/crontab`  
Ajouter à la fin la ligne.  
```vim  
# Program for each boot  
@reboot root ufw enable  
```  
## 3.8 Activer les logs de ufw.  
`ufw logging [on,medium, low]`  
voir le statut des logs.  
`ufw status verbose`  
Status: active  
Logging: on (medium)  
## 3.9 Sauvegarde ufw.  
Les fichiers des règles créés par ufw  sont localisés dans /var/lib/ufw.  
user.rules  
user6.rules  
Ces fichiers peuvent ếtre exportés  dans une autre machines alamlinux9 sous conditions  
que les dossiers /etc/ufw soient  identiques.  
  
  
  
  
  
  
