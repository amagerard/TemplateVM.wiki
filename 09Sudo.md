### [Home](./home)  
### RedHat9/TemplateVM.  
  
  
|[1- Installation](./01Installation)|[2- Network](./02Network)|[3- Firewall](./03Firewall)|[4- Selinux](./04Selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./05Logs)|[6- Certificates](./06Certificates)|[7- Mail](./07Mail)|[8- PassphraseSSH](./08PassphraseSSH)|  
|9- Sudo|[10- GnomeShell](./10GnomeShell)|[11- CloneVM](./11CloneVM)|[12- Volume](./12Volume)|  
|[13- Troubleshoot](./13Troubleshooting)|[14- Proxmox](./14Proxmox)|||  
  
# 9. Sudo root.  
## 9.1  principle.  
The user `<username>` does not know the root password.  
The root password is in a safe.  
## 9.2 Installation.  
`sudo` is already installed with Red Hat.  
`dnf install sudo`  if not installed.  
User must not be in group wheel  —> `cat /etc/group| grep wheel`.  
Open visudo.  
`visudo`  
Add or modify.  
```  
## User Aliases  
User_Alias   SUPER_ROOT = <username>  
#  
#  
## Allow SUPER_ROOT to run any commands anywhere  
SUPER_ROOT  ALL=(ALL)NOPASSWD:     ALL  
```  
The user `<username>` no longer needs the root password.  
It will type  `sudo su` to be root.  
  
