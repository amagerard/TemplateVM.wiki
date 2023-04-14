### [Almalinux](./home)   
### Almalinux/TemplateVM.  
|[1- Installation](./01Installation)|[2- Network](./02Network)|[3- Firewall](./03Firewall)|[4- Selinux](./04Selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./05Logs)|[6- Certificates](./06Certificates)|[7- Mail](./07Mail)|[8- PassphraseSSH](./08PassphraseSSH)|  
|[9- Sudo](./09Sudo)|[10- GnomeShell](./10GnomeShell)|[11- CloneVM](./11CloneVM)|[12- Volume](./12Volume)|  
|13- Troubleshoot||||  
  
# 13. Troubleshooting.  
### 13.1 date (2023-03-02)
Update iptables error.  
`dnf remove iptables-legacy`  
Update httpd error.  
`rm /etc/httpd/conf.d/ssl.conf`  
After update.    
`dnf update`  
`ufw enable` or `reboot`  
## 13.2 date (2023-04-14)  
Update selinux.  
Selinux is permissive but maybe following an update selinux remains enforcing.  
In reality it is a false enforcing.  

