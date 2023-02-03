### [Almalinux](./Almalinux)  


### Almalinux/TemplateVM  
  
|[1- Installation](./Installation)|[2- Reseaux](./reseaux)|[3- Pare-feu](./pare-feu)|[4- Selinux](./selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./logs)|[6- Certificats](./Certificats)|[7- Mail](./Mail)|[8- PassphraseSSH](./PassphraseSSH)|  
|[9- Sudo](./Sudo)|[10- Gnome-shell](./Gnome-shell)|[11- CloneVM](./CloneVM)|[12- Volume](./Volume)|  

  
# 7. Mail d'alerte.  
C'est recevoir des messages d'alertes par mail sur les dysfonctionnements  
détectés sur le serveur.  
  
## 7.1 msmtp.  
Cela ne fonctionne plus avec gmail, gmx etc ..  
Nous avons besoin d’un fournisseur de messagerie  qui autorise **passwordeval**.  
Je n’ai pas trouvé de solution pour masquer le mot de passe de déchiffrement.  
Mon fournisseur d'accès internet m’autorise cette solution.  
Il existe un vieux provider de 1996 qui permet cette solution.  
Pré-requis:  
- Serveur smtp du Provider.  
- Port du serveur smtp.  
- Les identifiants du compte de messagerie chez le provider.  
  
## 7.2 configuration msmtp.  
  
### 7.2.1 Installer le logiciel de messagerie.  
`dnf install msmtp`  
Copier le fichier msmtprc-user.example  
`cp /usr/share/doc/msmtp/msmtprc-user.example  /etc/msmtprc`  
### 7.2.2 Configuration pour le password de messagerie.  
Générer une identité avec gpg.  
Créer un dossier pour déposer les fichiers.  
`mkdir /root/.dove`  
Créer un fichier pour mettre le mot de passe de votre compte de messagerie.  
`vi /root/.dove/msmtp-password`  
`<mot de passe du compte de messagerie>`  
Chiffrer le fichier /root/.dove/msmtp-password.  
`gpg -c --cipher-algo AES256 /root/.dove/msmtp-password`  
Bien retenir la passphrase.  
Cette commande créé un fichier /root/.dove/msmtp-password.gpg.  
Créer un fichier txt pour mettre la passphrase.  
`touch /root/.dove/file.txt`  
`vi /root/.dove/file.txt`  
`<votre passphrase>`  
Vérifier votre mot de passe de messagerie.  
`gpg2 --batch --passphrase-file /root/.dove/file.txt --quiet --for-your-eyes-only --no-tty --decrypt /root/.dove/msmtp-password.gpg`  
###  7.2.3 Configuration pour votre provider de messagerie.  
Modifier  le fichier:  
`vi /etc/msmtprc`  
```erlang  
#modifier ou ajouter  
defaults  
port 587  
tls on  
tls_starttls on  
account <votre provider>  
host  <smtp de votre provider>  
from <votre adresse mail>  
auth on  
user <votre identifiant de messagerie> C’est parfois le même  que  l’adresse mail  
passwordeval  "gpg2  --batch --passphrase-file /root/.dove/file.txt --quiet --for-your-eyes-only  --no-tty --decrypt /root/.dove/msmtp-password.gpg"  
account default : <votre provider> 
# 
#Mettre un # devant les lignes des autres comptes  
``` 
Mettre les restrictions sur /root/.dove.  
`chmod -R  600 /root/.dove`  
Mettre les restrictions sur /etc/msmtprc.  
`chmod 600 /etc/msmtprc`  
### 7.2.4 Test  
`echo -e "Subject: Coucou je suis là " | msmtp -t  <adresse destinaire messagerie>`  
  
  
  
  
