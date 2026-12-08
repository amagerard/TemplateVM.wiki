
  
### [Home](./home)  
### RedHat10/TemplateVM.  
|[1- Installation](./101Installation)|[2- Network](./102Network)|[3- Firewall](./103Firewall)|[4- Selinux](./104Selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./105Logs)|[6- Certificates](./106Certificates)|[7- PassphraseSSH](./107PassphraseSSH)|[8- Sudo](./108Sudo)|  
|[9- GnomeShell](./109GnomeShell)|[10- Volumes](./110Volumes)|11- Proxmox|[12- Troubleshoots](./112Troubleshoots)|  
  
  
# 11. Proxmox  
  
  
## 11.1 Spice.  
__Warning__:  
Spice is  deprecated. with RedHat.  
Red Hat recommends using alternate solutions for remote display streaming.  
For remote console access, use the VNC protocol.  
Please use Debian to access the Proxmox administration interface.  
  
__SPICE__ Simple Protocol for Independent Computing Environments.  
  
Spice is a graphical interface for remote desktop.  
You can add usb  and audio devices to the VM.  
  
Check that spice-vdagent is installed on the VM.  
`rpm -qa | grep spice-vdagent`  
```  
spice-vdagent-0.22.1-7.el10.x86_64  
```  
Check that virt-viewer is installed on your computer.  
Example for debian.  
`dpkg --list| grep virt-viewer`  
```  
virt-viewer   11.0-2 Displaying the graphical console of a virtual machine  
```  
  
Go to VM settings.  
Hardware:  
Display: VirtIO-GPU,memory 128M.  
Add  
USB device : Spice port  
Audio device: ich9-intel-hda SPICE  
  
Options:  
QEMU Guest agent enabled.  
SPICE Ehancements : Folder Sharing et all (root permission).  

GoogleChrome.  
Start the VM and choose Spice console and click on the file that belonged to the screen.  
You will have sound and usb mounts from your computer if you add it in the VM settings.  

Firefox does not recognize the file.  
With KDE 6, a popup appears in the notifications.  



  
