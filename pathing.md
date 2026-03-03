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

# change the ownership and permissio

<img width="736" height="79" alt="image" src="https://github.com/user-attachments/assets/6f7c0093-46b4-49c9-800f-14e7ec763277" />


[oracle@localhost dbhome_1]$ cd OPatch/


[oracle@localhost OPatch]$ ls -l
total 168
drwxrwxr-x.  7 oracle oinstall    83 Apr 13  2022 auto
drwxrwxr-x.  2 oracle oinstall    31 Apr 13  2022 config
-rwxrwxr-x.  1 oracle oinstall   589 Apr 13  2022 datapatch
-rwxrwxr-x.  1 oracle oinstall   627 Apr 13  2022 datapatch.bat
drwxrwxr-x.  2 oracle oinstall    90 Apr 13  2022 docs
-rwxrwxr-x.  1 oracle oinstall 23550 Apr 13  2022 emdpatch.pl
drwxrwxr-x.  2 oracle oinstall  4096 Apr 13  2022 jlib
drwxrwxr-x.  6 oracle oinstall  4096 Mar 23  2022 jre
drwxrwxr-x.  8 oracle oinstall  4096 Apr 13  2022 modules
drwxrwxr-x.  5 oracle oinstall    58 Apr 13  2022 ocm
****-rwxrwxr-x.  1 oracle oinstall 49873 Apr 13  2022 opatch****
drwxrwxr-x. 15 oracle oinstall  4096 Apr 13  2022 OPatch


# check the version of opatch

'./opatch version'

<img width="417" height="93" alt="image" src="https://github.com/user-attachments/assets/3bd67d1f-fc9e-4172-9e00-58f4feeb5604" />

<img width="555" height="148" alt="image" src="https://github.com/user-attachments/assets/fd71aeff-c64e-4c26-9566-6ee4e02c9522" />



#read readme.html file 'firefox README.html &'

#change the ownership and the permission



<img width="586" height="136" alt="image" src="https://github.com/user-attachments/assets/b5eced79-7a1d-4d07-a812-39b3407ea4dd" />




<img width="297" height="410" alt="image" src="https://github.com/user-attachments/assets/06194c3e-3ce5-417d-a6bf-5a0658298c21" />


# backup database


'backup database plus archivelog;'



<img width="843" height="379" alt="image" src="https://github.com/user-attachments/assets/436b8361-42c9-472c-bd18-9f44681e3330" />


# shutdown database

'shutdown immediate;'

# prerequisite 


<img width="1347" height="347" alt="image" src="https://github.com/user-attachments/assets/51ff1776-9ae7-4dda-bdd8-94efb563031c" />


<img width="1357" height="402" alt="image" src="https://github.com/user-attachments/assets/64d33da3-a3ed-469c-ab90-177d720b0629" />


# creating a script file

'/tmp/patch_list_dbhome.txt'

'vi /tmp/patch_list_dbhome.txt'


<img width="621" height="79" alt="image" src="https://github.com/user-attachments/assets/dc8543d6-2b0e-443d-acf0-78636bb7cb2c" />

# changing the permission

# check the database status

<img width="736" height="76" alt="image" src="https://github.com/user-attachments/assets/c544f8e1-7635-4a88-8c7e-387d0fef08dc" />

# check listener

<img width="1191" height="105" alt="image" src="https://github.com/user-attachments/assets/92dc4027-d1c7-492d-a815-7d92e309971b" />

# check database status

data base shutdown

# system check

<img width="1332" height="424" alt="image" src="https://github.com/user-attachments/assets/2dc04adb-9e77-40be-8b17-d1f84cca8d42" />

# apply patch

'/u01/app/oracle/product/19.0.0/dbhome_1/OPatch/opatch apply /u01/app/oracle/product/19.0.0/dbhome_1/33859214/33803476/33806152'


<img width="1350" height="348" alt="image" src="https://github.com/user-attachments/assets/28f0a8d7-dbf3-4af9-b4d9-723e81277c0e" />


<img width="1117" height="113" alt="image" src="https://github.com/user-attachments/assets/544de58d-c76d-4405-b788-6247bbebae43" />


# start the database preceded by setting up the enviroment


# ./datapatch –verbose


<img width="820" height="475" alt="image" src="https://github.com/user-attachments/assets/58c0b007-3aba-4265-843a-763bc4541fd2" />


<img width="1264" height="424" alt="image" src="https://github.com/user-attachments/assets/b448cd2b-e4b7-4fe5-b0f0-eb0072269f5a" />

# 'select count(*) from all_objects where status ='VALID';'


<img width="700" height="295" alt="image" src="https://github.com/user-attachments/assets/5d0a25dd-c902-40e0-820a-603f84b72ee5" />


# 'select count(*) from all_objects where status ='VALID' group by owner;'


# run script for valid object

'@?/rdbms/admin/utlrp.sql'


<img width="822" height="387" alt="image" src="https://github.com/user-attachments/assets/d0981d66-7220-4c13-9b7a-69ebdacc3e13" />


<img width="603" height="143" alt="image" src="https://github.com/user-attachments/assets/8ce8bfbc-a148-45d1-965d-e6c93d9a39e5" />


# checking invalid objects


<img width="599" height="112" alt="image" src="https://github.com/user-attachments/assets/6cdf56eb-7a63-47db-9210-d63f541fca8e" />


<img width="1313" height="460" alt="image" src="https://github.com/user-attachments/assets/87301547-5b87-4ae8-9e2b-df19b9386cee" />

# 'select * from dba_registry_history order by action_time desc ;'




















