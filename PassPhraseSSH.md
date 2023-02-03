  
### [Almalinux](./Almalinux)  


### Almalinux/TemplateVM  
  
|[1- Installation](./Installation)|[2- Reseaux](./reseaux)|[3- Pare-feu](./pare-feu)|[4- Selinux](./selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./logs)|[6- Certificats](./Certificats)|[7- Mail](./Mail)|[8- PassphraseSSH](./PassphraseSSH)|  
|[9- Sudo](./Sudo)|[10- Gnome-shell](./Gnome-shell)|[11- CloneVM](./CloneVM)|[12- Volume](./Volume)|  


# 8. Accès SSH avec passphrase.  
## 8.1 principe.  
La connexion ssh du serveur distant  se fera  uniquement par passphrase à condition que:  
- l'administrateur du serveur distant vous  a créé un compte.  
- votre clé publique est enregistrée dans le `/home/<username>/.ssh/authorized_keys`  
  du  serveur distant,  
- votre clé privé  est installé  dans le `/home/<username>/.ssh` de votre machine.  
## 8.2 Création des clés.  
Votre machine est un système Unix  (Ubuntu, Debian ,RedHat,freebsd,Mac ..).  
Pour les Mac, le home directory est `/Users/<username>`.  
Ouvrir un terminal sur votre machine (pas du serveur  distant).  
Session de votre `<username>` (pas en root , pas de sudo).  
`mkdir /home/<username>/.ssh`  
Si vous avez déjà dans `/home/<username>/.ssh` les fichiers id_rsa et id_rsa.pub,  
Je vous conseille  d’en faire une copie.  
`ssh-keygen -t rsa  -b 4096 -C  <username>@<domain>`  
```vim  
Enter file in which to save the key (/home/teacher/.ssh/id_rsa):  
Enter passphrase (empty for no passphrase): Mag6@ndm&re  
```  
Vous ne devez pas oublier votre passphrase.  
`ls –la /home/<username>/.ssh`  
id_rsa  —> private.  
id_rsa.pub —> publique.  
  
## 8.3 Copie de la clé publique.  
Copier le contenu de votre clé publique dans le fichier `/home/<username>/.ssh/authorized_keys`  
du serveur  distant autorisant la connexion ssh.  
Cette commande vous facilite le transfert de la copie.  
`ssh-copy-id -i ~/.ssh/id_rsa.pub <username>@<ipaddress serveur  distant>`  
  
Sur la serveur distant, vérifier si la clé publique est présente.  
`cat /home/<username>/.ssh/authorized_keys`  
  
Session root  du serveur distant  
`chmod 700 /home/<username>/.ssh`  
`chmod 600 /home/<username>/.ssh/authorized_keys`  
  
Session `<username>`de votre machine:  
`chmod 700 /home/<username>/.ssh`  
`chmod 600 /home/<username>/.ssh/*`  
  
Conserver les  copies de vos clés public et privé dans un coffre-fort et  
pas sur votre machine.  
  
## 8.4 Configuration ssh sur le serveur distant.  
Session root  de la machine distante:  
Configuration de `/etc/ssh/sshd_config` sur la machine distante.  
`vi /etc/ssh/sshd_config`  
```vim  
#modifier ou ajouter  
Port 22  
StrictModes yes  
PermitRootLogin no  
AllowUsers <username>  
PubkeyAuthentication yes  
AuthorizedKeysFile      .ssh/authorized_keys  
PasswordAuthentication no  
```  
Configuration de /etc/sshd_config.d/50-redhat.conf.  
`vi /etc/ssh/sshd_config.d/50-redhat.conf`  
```vim  
ChallengeResponseAuthentication no  
GSSAPIAuthentication yes  
GSSAPICleanupCredentials no  
X11Forwarding yes  
UsePAM yes  
PrintMotd no  
```  
Redemarrer le service ssh.  
`systemctl restart sshd`  
  
## 8.5 Accès ssh sur le serveur distant.  
Pour accéder au serveur distant : ssh `<username>@<serveur distant>`.  
Mot de passe de la passphrase `<obligatoire>`.  
  
## 8.6 Créer une clé de type ed25519 (plus secure).  
`ssh-keygen -o -a 256 -t ed25519 -C <username>@<domain>`  
Reprendre la même procédure pour exporter la clé dans le `/home/<username>/.ssh/authorized_keys` sur la machine distante.  
  
## 8.7 Rejet de la connexion.  
La connexion peut être rejetée car il faut vider votre  `/home/<username>/.ssh/known_hosts`.  
`> /home/<username>/.ssh/known_hosts`  
  
## 8.8 Accès ssh à partir d'une machine windows.  
La solution la plus facile...  
  
-  Vous avez une clé privé et publique.  
-  Sous Windows, télécharger  PUTTYgen et Putty-installer de `https://www.putty.org/`.  
-  Ouvrir PUTTYgen —> conversion —> import de votre clé privé.  
-  Sauvegarder la clé privé  en format ppk.  
-  Lancer Putty. Aller dans Connection, SSH, Auth et Crédentials.  
-  Mettre uniquement que la clé privé format ppk.  
  
Si vous n’avez pas de clé privé.  
Putty peut la créer mais il vous faudra un peu de votre patience pour mettre en format acceptable la clé publique.  
https://www.tutos.eu/3194  vous donne la procédure.  
  
Astuce : démarrer votre machine  avec une clé bootable «live almalinux»  
et créer vos clés.  
