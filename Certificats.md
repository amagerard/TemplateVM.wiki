### [Almalinux](./Almalinux)  


### Almalinux/TemplateVM  
  
|[1- Installation](./Installations)|[2- Reseaux](./reseaux)|[3- Pare-feu](./pare-feu)|[4- Selinux](./selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./logs)|[6- Certificats](./Certificats)|[7- Mail](./Mail)|[8- PassphraseSSH](./PassphraseSSH)|  
|[9- Sudo](./Sudo)|[10- Gnome-shell](./Gnome-shell)|[11- CloneVM](./CloneVM)|[12- Volume](./Volume)|  



# 6. Créer  un certificat autosigné.  
  
  
## 6.1 Configuration des fichiers SSL.  
```  
Acronyme      Français                      Anglais  
CA          Autorité de certification     Certificat Authority  
KEY         Clé privée                    Private key  
CSR         Demande de signature          Certificat Signing Request  
CRT         Certificat                    Certificat  
```  
Créer un lien pour le dossier de la clé privé.  
`ln -s /etc/pki/tls/private /etc/ssl/private`  
  
## 6.2 Configurer une Autorité de Certification.  
  
### 6.2.1 Type RSA.  
#### 6.2.1.1  Création CA.  
  
Créer notre CA.key (clé de type RSA).  
`openssl genrsa -out /etc/ssl/private/CA.key 4096`  
Créer une demande de signature CA.csr pour sa CA.key (clé de type RSA).  
`openssl req -new  -days 1460 -key /etc/ssl/private/CA.key -out /etc/ssl/certs/CA.csr`  
```erlang  
CountryName (2 letter code) [XX]:FR  
State or Province Name (full name) []:France  
Locality Name (eg, city) [Default City]:Versailles  
Organization Name (eg, company) [Default Company Ltd]:Ol26modk   
Organizational Unit Name (eg, section) []:office  
Common Name (eg, your name or your server's hostname) []:dns.ol26modk.com  
Email Address []:support@ol26modK.com  
```  
Créer une signature à partir de CA.csr et CA.key  (clé de type RSA).  
`openssl x509 -req -days 1460 -in /etc/ssl/certs/CA.csr -out /etc/ssl/certs/CA.crt -signkey /etc/ssl/private/CA.key`  
On obtient 3 certificats.  
/etc/ssl/private/CA.key  
/etc/ssl/certs/CA.csr  
/etc/ssl/certs/CA.crt  
Le CA.csr n'est plus utile.  
`rm /etc/ssl/certs/CA.csr`  
  
#### 6.2.1.2 Configuration pour les futures demandes CSR.  
```  
Cette configuration est necéssaire pour  signer vos  futures demandes de certificats   
de vos machines à partir de la CA qui fait office d'autorité de certification.  
```  
`cp /etc/ssl/openssl.cnf  /etc/ssl/openssl.cnf-backup`  
`mkdir /etc/pki/tls/newcerts`  
`mkdir /etc/pki/tls/ca`  
`ln -s /etc/pki/tls/newcerts  /etc/ssl`  
`ln -s /etc/pki/tls/ca /etc/ssl`  
  
`touch /etc/ssl/ca/index.txt`  
`touch /etc/ssl/ca/serial`  
`echo '01' > /etc/ssl/ca/serial`  
  
Modifier  le fichier /etc/ssl/openssl.cnf.  
Ce sont uniquement les lignes suivantes.  
`vi /etc/ssl/openssl.cnf`  
```vim  
# modifier ou ajouter  
[ CA_default ]  
dir             = /etc/ssl   
database        = $dir/ca/index.txt  
certificate     = $dir/certs/CA.crt  
private_key     = $dir/private/CA.key  
serial          = $dir/ca/serial  
crlnumber       = $dir/ca/crlnumber  
crl             = $dir/ca/crl.pem  
default_md      = sha256  
[ req ]  
default_md      = sha256  
```  
### 6.2.2 Type ECC.  
#### 6.2.2.1  Création de la  CA  
ECC veut dire Elliptic Curve Cryptography.  
Créer la clé privé  CA-ecc.key.  
`openssl ecparam -genkey -name prime256v1 -out /etc/ssl/private/CA-ecc.key`  
Créer une demande de signature CA.csr pour sa CA.key (clé de type ECC).  
`openssl req -new -sha256 -key /etc/ssl/private/CA-ecc.key -nodes -out /etc/ssl/certs/CA-ecc.csr`  
Créer une signature à partir de CA.csr et CA.key  (clé de type ECC).  
`openssl x509 -req -days 1460 -in /etc/ssl/certs/CA-ecc.csr -out /etc/ssl/certs/CA-ecc.crt -signkey /etc/ssl/private/CA-ecc.key`  
On obtient 3 certificats  
/etc/ssl/private/CA-ecc.key  
/etc/ssl/certs/CA-ecc.csr  
/etc/ssl/certs/CA-ecc.crt  
Le CA-ecc.csr n'est plus utile.  
`rm /etc/ssl/certs/CA-ecc.csr`  
  
#### 6.2.2.2 Configuration pour les futures demandes CSR.  
C'est la même procédure que le 7.2.1.2.  
Si déjà fait, remplacer:  
dans le fichier " /etc/ssl/openssl.cnf" CA.crt par CA-ecc.crt et CA.key par CA-ecc.key  
  
## 6.3 Création certificat autosigné.  
Je vous propose comme exemple "srv1" pour le nom de votre machine.  
### 6.3.1 Type RSA.  
Prérequis :7.2.1 fait.  
Créer la clé privé de srv1.  
`openssl genrsa  -out /etc/ssl/private/srv1.key 4096`  
Créer la demande csr de srv1.  
`openssl req -new  -days 365 -key /etc/ssl/private/srv1.key -out /etc/ssl/certs/srv1.csr`  
```erlang  
Country Name (2 letter code) [XX]:FR  
State or Province Name (full name) []:France  
Locality Name (eg, city) [Default City]:Versailles  
Organization Name (eg, company) [Default Company Ltd]:Ol26modk  
Organizational Unit Name (eg, section) []:office  
Common Name (eg, your name or your server's hostname) []:srv1.ol26modk.com  
Email Address []:support@ol26modk.com  
```  
Signature de la demande srv1.csr qui en retour sera srv1.crt.  
`openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/srv1.crt -in /etc/ssl/certs/srv1.csr`  
On obtient 3 certificats.  
/etc/ssl/private/srv1.key  
/etc/ssl/certs/srv1.csr  
/etc/ssl/certs/srv1.crt  
Le srv1.csr n'est plus utile.  
rm /etc/ssl/certs/srv1.csr  
### 6.3.2 Type ECC.  
Créer une CA de type ECC.  
prérequis : 7.2.2 fait.  
Créer la clé privé  srv1-ecc.key.  
`openssl ecparam -genkey -name prime256v1 -out /etc/ssl/private/srv1-ecc.key`  
Créer  la demande CSR de srv1.  
`openssl req -new -sha256 -key /etc/ssl/private/srv1-ecc.key -nodes -out /etc/ssl/certs/srv1-ecc.csr`  
```erlang  
Country Name (2 letter code) [XX]:FR  
State or Province Name (full name) []:France  
Locality Name (eg, city) [Default City]:Versailles  
Organization Name (eg, company) [Default Company Ltd]:Ol26modk  
Organizational Unit Name (eg, section) []:office  
Common Name (eg, your name or your server's hostname) []:srv2.ol26modk.com  
Email Address []:support@ol26modk.com  
```  
Signature de la demande srv1-ecc.csr  qui en retour sera srv1-ecc.crt.  
`openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/srv1-ecc.crt -in /etc/ssl/certs/srv1-ecc.csr`  
On obtient 3 certificats.  
/etc/ssl/private/srv1-ecc.key  
/etc/ssl/certs/srv1-ecc.csr  
/etc/ssl/certs/srv1-ecc.crt  
Le srv1-ecc.csr n'est plus utile.  
`rm /etc/ssl/certs/srv1-ecc.csr`  
## 6.4 Changement des permissions.  
`chmod 400 /etc/ssl/private/*`  
`chmod 600 /etc/ssl/certs/*`  
`chmod 700 /etc/ssl`  
  
