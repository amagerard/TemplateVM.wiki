### [Almalinux](./Almalinux)  


### Almalinux/TemplateVM  
  
|[1- Installation](./Installation)|[2- Reseaux](./reseaux)|[3- Pare-feu](./pare-feu)|[4- Selinux](./selinux)|  
|:---|:---|:---|:---|  
|[5- Logs](./logs)|[6- Certificats](./Certificats)|[7- Mail](./Mail)|[8- PassphraseSSH](./PassphraseSSH)|  
|[9- Sudo](./Sudo)|[10- Gnome-shell](./Gnome-shell)|[11- CloneVM](./CloneVM)|[12- Volume](./Volume)|  

 
# 11. Clonage de TemplateVM  
Exemple :  
Je vais cloner TemplateVM pour créer la VM wikjs.  
Je m'autorise l’accès ssh de l esxi.  
`ssh root@IP de  l 'hypervisor`  
Je tape `df` pour visualiser les datastores.  
```erlang  
Filesystem        Bytes         Used    Available Use% Mounted on  
VMFS-6     999922073600 210197544960 789724528640  21% /vmfs/volumes/DATA-SSD4  
```  
`cd  /vmfs/volumes/DATA-SSD4`  
```erlang  
/vmfs/volumes/41d6677e-e994f23d-b0ba-001b217d646c]  
```  
`41d6677e-e994f23d-b0ba-001b217d646c` est l '`UUID` du disque qui correspond  
dans cet exemple à DATA-SSD4.  
Je créé  le dossier ou je souhaite  cloner la VM (ici wikijs).  
`mkdir  /vmfs/volumes/DATA-SSD4/wikijs`  
Je me  positionne exactement à l'endroit ou se trouve la VM à cloner.  
`cd /vmfs/volumes/DATA-SSD4/TemplateVM`  
```erlang  
-rw-------    1 root     root   2949672960 Jan 28 23:06 TemplateVM-flat.vmdk  
-rw-------    1 root     root        270840 Jan 28 23:06 TemplateVM.nvram  
-rw-------    1 root     root           553 Jan 28 13:26 TemplateVM.vmdk  
-rw-r--r--    1 root     root             0 Jan 21  2005 TemplateVM.vmsd  
-rwxr-xr-x    1 root     root          3660 Jan 28 23:06 TemplateVM.vmx  
-rw-------    1 root     root           150 Jan 26 16:08 TemplateVM.vmxf  
```  
Le fichier à cloner a l 'extension .vmdk.  
Ce n'est pas le fichier qui a `flat` dans son nom.  
Je renomme le fichier de la VM de destination.  
`vmkfstools -i TemplateVM.vmdk -d thin /vmfs/volumes/DATA-SSD4/wikijs/wikijs.vmdk`  
Je copie les fichiers qui ont les extensions .nvram , .vmsd, .vmx, .vmxf en les renommant.  
`cp TemplateVM.vmxf  /vmfs/volumes/DATA-SSD4/wikijs/wikijs.vmxf`  
`cp TemplateVM.vmsd  /vmfs/volumes/DATA-SSD4/wikijs/wikijs.vmsd`  
`cp TemplateVM.nvram  /vmfs/volumes/DATA-SSD4/wikijs/wikijs.nvram`  
`cp TemplateVM.vmx  /vmfs/volumes/DATA-SSD4/wikijs/wikijs.vmx`  
Le fichier de configuration de la VM est celui qui a l 'extension .vmx  
`vi /vmfs/volumes/DATA-SSD4/wikijs/wikijs.vmx`  
Je renomme tous les   `TemplateVM` en `wikijs`.  
La commande ci-dessous le fait automatiquement.  
Je me  positionne dans `/vmfs/volumes/DATA-SSD4/wikijs/`.  
`sed -i -e "s/TemplateVM/wikijs/g" wikijs.vmx`  
Ma VM  `wikijs` est prête.  
A partir de l 'interface web de gestion de l'ESXi.  
Je créé  une machine virtuelle existante  à partir du fichier avec l'extension vmx.  
  
  
