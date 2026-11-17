
  
### [Home](./home)  
### RedHat10/TemplateVM.  
  
  
|[1- Installation](./101Installation)|[2- Network](./102Network)|[3- Firewall](./103Firewall)|[4- Selinux](./104Selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./105Logs)|[6- Certificates](./106Certificates)|[7- PassphraseSSH](./107PassphraseSSH)|8- Sudo|  
|[9- GnomeShell](./109GnomeShell)|[10- Volumes](./110Volumes)|[11- Proxmox](./111Proxmox)|[12- Troubleshoots](./112Troubleshoots)|  
  
# 8. Sudo root.  
## 8.1  Principle.  
The user `<username>` does not know the root password.  
The root password is in a safe.  
## 8.2 Installation.  
`sudo` is already installed with Red Hat.  
`dnf install sudo`  if not installed.  
User must not be in group wheel  —> `cat /etc/group| grep wheel`.  
Open visudo.  
`visudo`  
On RedHat, it is the vim editor.  
On Debian, it's the nano editor.  
Add or modify User_Alias and SUPER_ROOT.  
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
  
