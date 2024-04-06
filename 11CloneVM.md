  
  
### [Almalinux](./home)  
  
  
### Almalinux/TemplateVM  
  
|[1- Installation](./01Installation)|[2- Network](./02Network)|[3- Firewall](./03Firewall)|[4- Selinux](./04Selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./05Logs)|[6- Certificates](./06Certificates)|[7- Mail](./07Mail)|[8- PassphraseSSH](./08PassphraseSSH)|  
|[9- Sudo](./09Sudo)|[10- GnomeShell](./10GnomeShell)|11- CloneVM|[12- Volume](./12Volume)|  
|[13- Troubleshoot](./13Troubleshooting)||||    
  
# 11. Clone TemplateVM.  
## 11.1 Clone to hypervisor.  
Example:  
I will clone TemplateVM to create the wikijs VM.  
I allow myself ssh access to the esxi.  
`ssh root@Hypervisor IP`  
I type `df` to view the datastores.  
```  
Filesystem        Bytes         Used    Available Use% Mounted on  
VMFS-6     999922073600 210197544960 789724528640  21% /vmfs/volumes/DATA-SSD4  
```  
`cd  /vmfs/volumes/DATA-SSD4`  
```  
/vmfs/volumes/41d6677e-e994f23d-b0ba-001b217d646c]  
```  
`41d6677e-e994f23d-b0ba-001b217d646c` is the  `UUID` of the disk which corresponds  
in this example to DATA-SSD4.  
I created the folder where I want to clone the VM (here wikijs).  
`mkdir  /vmfs/volumes/DATA-SSD4/wikijs`  
I position myself exactly where the VM to be cloned is.  
`cd /vmfs/volumes/DATA-SSD4/TemplateVM`  
```  
-rw-------    1 root     root   2949672960 Jan 28 23:06 TemplateVM-flat.vmdk  
-rw-------    1 root     root        270840 Jan 28 23:06 TemplateVM.nvram  
-rw-------    1 root     root           553 Jan 28 13:26 TemplateVM.vmdk  
-rw-r--r--    1 root     root             0 Jan 21  2005 TemplateVM.vmsd  
-rwxr-xr-x    1 root     root          3660 Jan 28 23:06 TemplateVM.vmx  
-rw-------    1 root     root           150 Jan 26 16:08 TemplateVM.vmxf  
```  
The file to be cloned has the extension .vmdk.  
This is not the file that has `flat` in its name.  
I clone et  rename the destination VM file.  
`vmkfstools -i TemplateVM.vmdk -d thin /vmfs/volumes/DATA-SSD4/wikijs/wikijs.vmdk`  
I copy files that have .nvram , .vmsd, .vmx, .vmxf extensions renaming them.  
`cp TemplateVM.vmxf  /vmfs/volumes/DATA-SSD4/wikijs/wikijs.vmxf`  
`cp TemplateVM.vmsd  /vmfs/volumes/DATA-SSD4/wikijs/wikijs.vmsd`  
`cp TemplateVM.nvram  /vmfs/volumes/DATA-SSD4/wikijs/wikijs.nvram`  
`cp TemplateVM.vmx  /vmfs/volumes/DATA-SSD4/wikijs/wikijs.vmx`  
The VM configuration file is the one with the extension .vmx.  
`vi /vmfs/volumes/DATA-SSD4/wikijs/wikijs.vmx`  
I rename all of them   `TemplateVM` to `wikijs`.  
The command below does this automatically.  
I position myself in  `/vmfs/volumes/DATA-SSD4/wikijs/`.  
`sed -i -e "s/TemplateVM/wikijs/g" wikijs.vmx`  
My VM  `wikijs` is ready.  
From the ESXi management web interface.  
I create an existing virtual machine from the file with extension vmx.  
