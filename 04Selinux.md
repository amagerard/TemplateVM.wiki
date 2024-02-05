  
  
### [Almalinux](./home)  
  
  
### Almalinux/TemplateVM  
  
 |[1- Installation](./01Installation)|[2- Network](./02Network)|[3- Firewall](./03Firewall)|4- Selinux|  
|:---|:---|:---|:---|  
|[5- Logs](./05Logs)|[6- Certificats](./06Certificats)|[7- Mail](./07Mail)|[8- PassphraseSSH](./08PassphraseSSH)|  
|[9- Sudo](./09Sudo)|[10- GnomeShell](./10GnomeShell)|[11- CloneVM](./11CloneVM)|[12- Volume](./12Volume)|  
|[13- Troubleshoot](./13Troubleshooting)||||    
  
  
# 4. SELINUX.  
 
## 4.1 Disable selinux.  

  
“Permissive” temporary deactivation  `setenforce 0`.  
Temporary "enforcing” activation`setenforce 1` .  
View status : `getenforce` ou   `sestatus`  


I advise against permanently disabling selinux.  
`more  /etc/selinux/config`  
`SELINUX=disabled`  
Always `SELINUX=enforcing` (**IMPORTANT**).  
```  
The passage in Selinux = Enforcing after a long period with the status Selinux = Disabled "could crash"  
at start -up the session openings of your machine.  
```
I offer you this solution.  
Selinux stay  "enforcing" but "permissive" on startup.   

`vi /etc/crontab`  
```  
# add to the end
# passage selinux permissive  
@reboot root setenforce 0    
```  
The status of selinux by default is "enforcing".  
I disable selinux at startup as if I were doing setenforce 0.    
Selinux has the status "permissive".  
I switch to selinux "enforcing" when I have finished and validated my installations.    

## 4.2 Selinux permissive.  
I remind you that selinux status permissive displays errors without stopping services.  

I have completed and validated all my installations.  
All services are active and no error detected.  
Before activating selinux, I stop all services and also on startup.  
`systemctl stop <service>`  
`systemctl disable <service>`   
 
Check the presence of setroubleshoot which will warn you of selinux errors and will offer you one or more solutions.  
`rpm -qa | grep setroubleshoot`  
`dnf install setroubleshoot`   
Restart the server.  
`reboot`  
 
After startup, open 2 linux terminals as root.    
1 linux terminal with the visualization of the logs : `journalctl -f`    
1 linux terminal to restart the services.  
Restart a service.    
`systemctl enable --now <service>`  
`systemctl status <service>`  
View messages from `journalctl -f` and apply solutions to correct errors.  
Repeat with the next service.  
Example: 
``` 
When you should report this as a bug.
   You can generate a local policy module to allow this access.
   Do
   allow this access for now by executing:
   # ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm
   # semodule -X 300 -i my-phpfpm.pp
```  
You must do.  
```  
ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm 
```  
The answer will be.   
``` 
******************** IMPORTANT ***********************
To make this policy package active, execute:

semodule -i my-phpfpm.pp
```  
Type the answer.  
`semodule -i my-phpfpm.pp`  



I advise you to look in `journalctl -f` if there is no Selinux error. 
## 4.3 Selinux enforcing. 
Switch selinux to enforcing.  
`setenforce enforcing`  
You start the same operations as permissive. 

When there are no more error selinux displayed in `Journalctl -f`  
You can permanently activate Selinux Enforcing.  

Switching to selinux "enforcing".   
`vi /etc/crontab`  

```  
# passage selinux enforcing  
#@reboot root setenforce 0  
```
`reboot`  
​

## 4.4 Crash session  "enforcing".    
If this happens to you, from an almalinux live cd, modify the file.    
`vi /ect/selinux/config`   
`SELINUX=disable`, without the "d" at the end.   
The error on startup will force selinux to repair.  
and you will have access to the administration of your machine.  

