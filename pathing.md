# introduction of patching

patching is process of applying updates that oracle has provide to us (dba) to fixing bugs

patching help dba's to fix bugs, security vulnerabilities and improve performance

# version of path

<img width="641" height="99" alt="image" src="https://github.com/user-attachments/assets/633567d1-1e8f-467e-ab99-13779342c2f1" />

here 19.3.0.0.0    3 is the base version

# To know the patch version

'./opatch version'

[oracle@localhost dbhome_1]$ cd OPatch
[oracle@localhost OPatch]$ ./OPatch version
-bash: ./OPatch: No such file or directory
[oracle@localhost OPatch]$ ./opatch version
OPatch Version: 12.2.0.1.17

OPatch succeeded.

# To Know when and how many patch applied

'./opatch lsinventory'

<img width="1276" height="365" alt="image" src="https://github.com/user-attachments/assets/d0fc80f7-f746-451d-9960-66dcdf7b87a8" />

<img width="700" height="471" alt="image" src="https://github.com/user-attachments/assets/9f765c49-12c3-4e23-8b92-73687c50d4b7" />

# unzip the patch to dbhome location

[root@localhost ~]# cd /media/sf_patch
[root@localhost sf_patch]# ls
p33859214_190000_Linux-x86-64.zip  p6880880_190000_Linux-x86-64.zip
[root@localhost sf_patch]# ll
total 3023380
-rwxrwx---. 1 root vboxsf 2971825968 Feb 19 21:59 p33859214_190000_Linux-x86-64.zip

-rwxrwx---. 1 root vboxsf  124109254 Feb 19 21:20 p6880880_190000_Linux-x86-64.zip

[root@localhost sf_patch]# unzip p33859214_190000_Linux-x86-64.zip -d /u01/app/oracle/product/19.0.0/dbhome_1

# make a copy of current patch to bkp_Opatch

'mv OPatch bkp_Opatch'

[oracle@localhost dbhome_1]$ ls -ltr|grep bkp_Opatch
drwxrwxr-x. 14 oracle oinstall       4096 Feb  7 21:34 bkp_Opatch

# unzip the utility tools under dbhome loation

'unzip p6880880_190000_Linux-x86-64.zip -d/u01/app/oracle/product/19.0.0/dbhome_1'



