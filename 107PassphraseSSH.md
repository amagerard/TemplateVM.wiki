
  
### [Home](./home)  
### RedHat10/TemplateVM.  
  
|[1- Installation](./101Installation)|[2- Network](./102Network)|[3- Firewall](./103Firewall)|[4- Selinux](./104Selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./105Logs)|[6- Certificates](./106Certificates)|7- PassphraseSSH|[8- Sudo](./108Sudo)|  
|[9- GnomeShell](./109GnomeShell)|[10- Volumes](./110Volumes)|[11- Proxmox](./111Proxmox)|[12- Troubleshoots](./112Troubleshoots)|  
# 7. SSH access with passphrase.  
## 7.1 principle.  
The ssh connection from the remote server (VM) will only be done by passphrase provided that:  
- the administrator of the remote server(VM) has created an account for you.  
- your public key is saved in the `/home/<username>/.ssh/authorized_keys` remote server (VM).  
- your private key is installed in  `/home/<username>/.ssh` your computer (Linux).  
## 7.2 Generate an ed25519 key.  
### 7.2.1 Your computer OS  is a Unix system (Ubuntu, Debian, RedHat, freebsd, Mac …).  
  
For Macs, the home directory is  `/Users/<username>`.  
Open a terminal on your computer (not from the remote server).  
Your session `<username>` (no root , no sudo).  
`mkdir /home/<username>/.ssh`  
If you already have in  `/home/<username>/.ssh` the id_ed25519 and id_ed25519.pub files,  
I advise you to make a copy.  
` ssh-keygen -t ed25519 -b 521  -C teacher@<your hostname`  
```  
Enter file in which to save the key (/home/teacher/.ssh/id_rsa):  
Enter passphrase (empty for no passphrase): Mag6@ndm&re  
```  
You must not forget your passphrase.  
`ls –la /home/<username>/.ssh`  
id_25519  —> private.  
id_25519.pub —> public.  
  
### 7.2.2 Your computer OS  is  windows.  
The easiest solution.  
Start your computer  with a “live almalinux” bootable usb  and create your keys.  
  
  
-  You have a private and public key.  
-  On Windows, download PUTTYgen and Putty-installer from `https://www.putty.org/`.  
-  Open PUTTYgen —> conversion —> import your private key.  
-  Save the private key in ppk format.  
-  Launch Putty. Go to Connection, SSH, Auth and Credentials.  
-  Put only the private key in ppk format.  
  
If you don't have a private key.  
Putty can create it, but it will take some patience to format the public key into an acceptable format.  
`https://www.tutos.eu/3194` (french)  gives you the procedure.  
  
  
## 7.3 Copy of Public Key to remote server (VM).  
Copy the contents of your public key to the `/home/<username>/.ssh/authorized_keys`  
remote server (VM) file authorizing the ssh connection.  
This command makes it easier for you to transfer the copy.  
`ssh-copy-id -i ~/.ssh/id_ed25519.pub <username>@<ipaddress remote server>`  
  
For Windows lovers,you will give your public key to the system administrator who manages the VM.  
  
On the remote server (VM), check if the public key is present.  
`cat /home/<username>/.ssh/authorized_keys`  
  
Remote server (VM) root session.  
`chmod 700 /home/<username>/.ssh`  
`chmod 600 /home/<username>/.ssh/authorized_keys`  
  
Session `<username>`of your computer:  
`chmod 700 /home/<username>/.ssh`  
`chmod 600 /home/<username>/.ssh/*`  
  
Keep copies of your public and private keys in a safe and not on your computer.  
  
## 7.4 Configuring ssh on the remote server (VM).  
Root session of the remote machine (VM):  
Configuration of `/etc/ssh/sshd_config` on the remote machine (VM).  
`vi /etc/ssh/sshd_config`  
```  
#modify or add  
Port 22  
StrictModes yes  
PermitRootLogin no  
AllowUsers <username>  
PubkeyAuthentication yes  
AuthorizedKeysFile      .ssh/authorized_keys  
PasswordAuthentication no  
PermitEmptyPasswords no  
```  
Restart the ssh service.  
`systemctl restart sshd`  
  
## 7.5  Ssh access to the remote server (VM).  
  
### 7.5.1 SSH access only with passphrase.  
To access the remote server (VM): ssh `<username>@<serveur distant>`.  
Passphrase password `<mandatory>`.  
  
### 7.5.2  Connection rejected.  
The connection may be rejected and the solution is to empty the content `/home/<username>/.ssh/known_hosts`.  
Clean  the known_hosts file.  
`> /home/<username>/.ssh/known_hosts`  
  
## 7.6 Generate  mldsa44-ed25519.  
Prerequisites:  
OpenSSH 10.6  (release date: October 2026).  
That's not possible with Red Hat 10.3.  
```  
OpenSSH_9.9p1, OpenSSL 3.5.9 29 Sep 2026  
```  
`ssh-keygen -t mldsa44-ed25519 -C "computer-example"`  
  
  
You can test with Debian 13.  
  
1- From debian.  
`vi /etc/apt/sources.list`  
Add this line.  
```  
deb http://deb.debian.org/debian sid main contrib non-free non-free-firmware  
```  
`apt-get update`  
`apt-get install openssh-client`  
`reboot`  
`vi /etc/apt/sources.list`  
Remove this line.  
```  
#deb http://deb.debian.org/debian sid main contrib non-free non-free-firmware  
```  
`apt-get update`  
`sshd -V`  
```  
OpenSSH_10.6p2  
```  
User session.  
`ssh-keygen -t mldsa44-ed25519 -C "my-debian-computer"`  
`ssh -i /home/<username>/.ssh/id_mldsa44_ed25519  <username>@<ip address debian remote server>`  
  
  
2- From  debian remote server.  
`sshd -V`  
```  
OpenSSH_10.6p2  
```  
`vi /etc/ssh/sshd_config`  
```  
Port 22  
StrictModes yes  
PermitRootLogin no  
AllowUsers <your username>  
PubkeyAuthentication yes  
PasswordAuthentication  no  
PermitEmptyPasswords no  
```  
`systemctl restart sshd`  
