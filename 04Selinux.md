  
  
### [Almalinux](./home)  
  
  
### Almalinux/TemplateVM  
  
 |[1- Installation](./01Installation)|[2- Network](./02Network)|[3- Firewall](./03Firewall)|4- Selinux|  
|:---|:---|:---|:---|  
|[5- Logs](./05Logs)|[6- Certificats](./06Certificats)|[7- Mail](./07Mail)|[8- PassphraseSSH](./08PassphraseSSH)|  
|[9- Sudo](./09Sudo)|[10- GnomeShell](./10GnomeShell)|[11- CloneVM](./11CloneVM)|[12- Volume](./12Volume)|  
|[13- Troubleshoot](./13Troubleshooting)||||    
  
  
# 4. SELINUX.  
  
## 4.1 Disable selinux.    
Noticed (2023/06/24).  
Permissive (permissive) mode can be considered a mode of debugging.  
The Selinux rules are questioned, access errors are recorded in the logs,  
but access will not be blocked.  
When Selinux is disabled (Disabled), access is not limited,  
and nothing is saved in the logs. 

To stop seeing these messages with selinux = permissive.  
`dnf remove troubleshoot`  
Be careful with selinux = enforcing.  
you need to install setroubleshoot.  

 
“Permissive” temporary deactivation  `setenforce 0`.  
Temporary "enforcing” activation`setenforce 1` .  
View status : `getenforce` ou   `sestatus`  
  
  
I advise against permanently disabling selinux.  
`more  /etc/selinux/config`  
`SELINUX=disabled`  
Always `SELINUX=enforcing` (**IMPORTANT**).  
```  
The passage in Selinux = Enforcing after a long period with  
the status Selinux = Disabled "could crash" at start -up the session openings 
of your machine.  
```  
I offer you this solution.  
Selinux still "enforcing" but "permissive" on startup.  
  
`vi /etc/crontab`  
```  
# add to the end  to activate Selinux permissive.  
@reboot root setenforce 0  
```  
The status of selinux by default is "enforcing".  
I disable selinux at startup as if I were doing setenforce 0.  
Selinux has the status "permissive".  
Permissive (permissive) mode can be considered a mode of debugging.  
The Selinux rules are questioned, access errors are recorded in the logs,  
but access will not be blocked.  
I switch to selinux "enforcing" when I have finished and validated my installations.  
  
## 4.2 Selinux Enforcing.  
I have completed and validated all my installations.  
All services are active and no error detected.  
Before activating selinux, I stop all services and also on startup.  
`systemctl stop <service>`  
`systemctl disable <service>`  
Switching to selinux "enforcing".  
`vi /etc/crontab`  
  
```  
# Put a # to activate Selinux Enforcing.  
#@reboot root setenforce 0  
```  
Check the presence of setroubleshoot which will warn you of selinux errors and will offer you one or more solutions.  
Verify that setroubleshoot is installed.  
`rpm -qa | grep setroubleshoot`  
If setroubleshoot is not installed.  
`dnf install setroubleshoot`  
Restart the server.  
`reboot`  
  
After startup, open 2 linux terminals as root.  
1 linux terminal with the visualization of the logs : `journalctl -f`  
1 linux terminal to restart the services.  
Restart a service.  
`systemctl enable --now <service>`  
`systemctl status <service>`  
View messages from "journalctl -f" and apply solutions to correct errors.  
Repeat with the next service.  
## 4.3 Crash session  "enforcing".  
If this happens to you, from an almalinux live cd, modify the file.  
`vi /etc/selinux/config`  
`SELINUX=disable`, without the "d" at the end.  
The error on startup will force selinux to repair.  
and you will have access to the administration of your machine.  
