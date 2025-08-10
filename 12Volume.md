### [Home](./home)  
### RedHat9/TemplateVM.  
|[1- Installation](./01Installation)|[2- Network](./02Network)|[3- Firewall](./03Firewall)|[4- Selinux](./04Selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./05Logs)|[6- Certificates](./06Certificates)|[7- Mail](./07Mail)|[8- PassphraseSSH](./08PassphraseSSH)|  
|[9- Sudo](./09Sudo)|[10- GnomeShell](./10GnomeShell)|[11- CloneVM](./11CloneVM)|12- Volume|  
|[13- Troubleshoot](./13Troubleshooting)|[14- Proxmox](./14Proxmox)|||  
  
# 12. Logical volume.  
`vgdisplay` displays the available space on the logical volume group.  
`vgdisplay`  
```  
Alloc PE / Size       5120 / 20.00 GiB  
Free  PE / Size       3882 / 15.16 GiB  
```  
You have 15.16G available for logical volumes.  
Example:  
`/dev/vgl0/var`  needs +4G.  
`lvextend -L+4G /dev/vgl0/var`  
`resize2fs /dev/vgl0/var`  
Refreshing the free space of the logical volume group.  
`vgdisplay`  
```  
Alloc PE / Size       6144 / 24.00 GiB  
Free  PE / Size       2858 / 11.16 GiB  
```  
You have 11.16G left.  
  
