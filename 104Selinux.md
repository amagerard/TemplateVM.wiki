### [Home](./home)  
### RedHat10/TemplateVM.  
  
|[1- Installation](./101Installation)|[2- Network](./102Network)|[3- Firewall](./103Firewall)|4- Selinux|  
|:---|:---|:---|:---|  
|[5- Logs](./105Logs)|[6- Certificates](./106Certificates)|[7- PassphraseSSH](./107PassphraseSSH)|[8- Sudo](./108Sudo)|  
|[9- GnomeShell](./109GnomeShell)|[10- Volumes](./110Volumes)|[11- Proxmox](./111Proxmox)|[12- Troubleshoots](./112Troubleshoots)|  
  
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
  
 ## 4.1 Selinux permissive.  
Verify that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot setools-console`  
  
  
## 4.2 Manage selinux.  
Selinux does not allow read or write access when starting services.  
To do this, stop the services and restart them. Seleinux will display the restrictions on the services.  
  
The command that displays the selinux messages is:  
`journalctl -t setroubleshoot`  
  
 To redo a clean journalctl.  
`journalctl --user --flush --rotate --vacuum-time=1s`  
`journalctl --flush --rotate --vacuum-time=1s`  

To clean all journalctl -f.   
`journalctl --vacuum-time=1s`   
  
To temporarily disable dont audit rules, allowing all denials to be logged:  
`semodule -DB`  
  
After re-running your denied scenario and finding denial messages using the previous steps,the following command enables dontaudit rules in the policy again:  
`semodule -B`  
  
 ## 4.3 Troubleshooting alerts.  
 You will need two terminal consoles.  
One to read selinux messages.  
One to authorize selinux rules.  
  
Open a console as root.  
`journalctl -f`  
or  
`journalctl -t setroubleshoot`  
  
Open another console as root.  
The log shows selinux errors and offers solution(s).  
`systemctl stop <services>`  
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
But this is not enough.  
Selinux blocks access to web applications.  
You must redo exactly all operations on the web interface and check for selinux errors in the log.  
  
## 4.4 Selinux enforcing.  
If you managed to delete all the selinux messages, I say congratulations.  
  
Switching to selinux "enforcing".  
`vi /etc/crontab`  
```  
# enable selinux enforcing  
#@reboot root setenforce 0  
```  
restart your server.  
`reboot` ou `init 6`  
  
## 4.5 Crash session  "enforcing".  
If this happens to you, from an Almalinux live cd, modify the file.  
`touch /.autorelabel`  
you will have access to the administration of your machine.  
  
## 4.6 Selinux garbage files.  
It's a good idea to create a folder in your user home and locate to it.  
The ausearch commands generate my-xxx.pp or my-xxx.te files, or some other extensions.    
This will make it easier to delete them.   

Otherwise to find these files.  

`cd /`  

`find . -name my-"*"`  

Only delete files ending with pp or te.  
It is possible that there are other extensions with 2 letters.  

`find . -name my-"*".pp -exec rm {} \;`  
  
  
  
  
