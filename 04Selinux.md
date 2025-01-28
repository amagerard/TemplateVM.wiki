### [amagerard/Home](./home)    
### RedHat/TemplateVM.  
  
|[1- Installation](./01Installation)|[2- Network](./02Network)|[3- Firewall](./03Firewall)|4- Selinux|  
|:---|:---|:---|:---|  
|[5- Logs](./05Logs)|[6- Certificats](./06Certificats)|[7- Mail](./07Mail)|[8- PassphraseSSH](./08PassphraseSSH)|  
|[9- Sudo](./09Sudo)|[10- GnomeShell](./10GnomeShell)|[11- CloneVM](./11CloneVM)|[12- Volume](./12Volume)|  
|[13- Troubleshoot](./13Troubleshooting)||||   
  
  # 4. Selinux  
Noticed (2024/04/31).  
I don't turn selinux off or disabled.  
Permissive (permissive) mode can be considered a mode of debugging.  
The Selinux rules are questioned, access errors are recorded in the logs,  
but access will not be blocked.  
When Selinux is disabled (Disabled), access is not limited,  
and nothing is saved in the logs.  
  
Switching to selinux "permissive".  
Online:  
`setenforce 0`  
  
Or permanent :  
`vi /etc/crontab`  
```  
# enable selinux "permissive"  
@reboot root setenforce 0  
```  
And `reboot`  
  
## 4.1 Selinux enforcing.  
Verify that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot setools-console`  
  
Put selinux enforcing.  
`setenforce 1`  
  
Stop services.  
`systemctl stop  <service>`  
  
  
 ## 4.2 Troubleshooting alerts.  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
#### 4.2.1 Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl start <service>`  
`systemctl status <service>`  
Restart the service as many times until you no longer have selinux alert messages.  
  
View the log which will show selinux errors and offer you a solution.  
  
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
  
After fixing all selinux alerts.  
Check services.  
```  
systemctl start  <service>  
systemctl status <service>  
```  
#### 4.2.2 Show selinux errors.  
You find the selinux errors:  
`journalctl | grep ausearch`  
There are many because these errors are often the same.  
  
You must do for each error.  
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
  
To redo a clean journalctl.  
`journalctl --user --flush --rotate --vacuum-time=1s`  
`journalctl --flush --rotate --vacuum-time=1s`  
  
#### 4.2.3 Finally, you can permanently enable selinux enforcing.  
Switching to selinux "enforcing".  
`vi /etc/crontab`  
```  
# enable selinux enforcing  
#@reboot root setenforce 0  
```  
restart your server.  
`reboot` ou `init 6`  
  
## 4.3 Crash session  "enforcing".       
If this happens to you, from an almalinux live cd, modify the file.      
`vi /etc/selinux/config`     
`SELINUX=disable`, without the "d" at the end.   
`touch /.autorelabel`  
The error on startup will force selinux to repair.  
and you will have access to the administration of your machine.  
