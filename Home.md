## Welcome to the connectome wiki!
Currently we created our AMI's using starcluster and C-PAC for testing.   

## C-PAC AMI 
[Installed packages](https://gist.github.com/cocoy/6cabe4f7f1f241e458fa2831be36fe0e/7bd27e3d2cadcdeb4f89b1409189ffa51ec85c7b)  

Setup: 
```
Setup for freesurfe on our C-PAC Starcluster AMI:
Setting up environment for FreeSurfer/FS-FAST (and FSL)
FREESURFER_HOME   /opt/freesurfer
FSFAST_HOME       /opt/freesurfer/fsfast
FSF_OUTPUT_FORMAT nii.gz
SUBJECTS_DIR      /opt/freesurfer/subjects
MNI_DIR           /opt/freesurfer/mni
FSL_DIR           /usr/share/fsl/5.0

root@master:~# qhost
HOSTNAME                ARCH         NCPU  LOAD  MEMTOT  MEMUSE  SWAPTO  SWAPUS
-------------------------------------------------------------------------------
global                  -               -     -       -       -       -       -
master                  linux-x64       1  0.05    2.0G  167.6M     0.0     0.0
node001                 linux-x64       1  0.06    2.0G  148.1M     0.0     0.0
root@master:~# 

C-PAC NODE File setup: 

root@node001:~# df -kh
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvda1       99G   18G   77G  19% /
none            4.0K     0  4.0K   0% /sys/fs/cgroup
udev            994M   12K  994M   1% /dev
tmpfs           201M  804K  200M   1% /run
none            5.0M     0  5.0M   0% /run/lock
none           1001M   72K 1001M   1% /run/shm
none            100M   12K  100M   1% /run/user
master:/home     99G   18G   77G  19% /home

``` 

## CentOS AMI
[Installed Packages] (https://gist.github.com/cocoy/6cabe4f7f1f241e458fa2831be36fe0e/7bd27e3d2cadcdeb4f89b1409189ffa51ec85c7b)

```
[root@master ~]# qhost
HOSTNAME                ARCH         NCPU  LOAD  MEMTOT  MEMUSE  SWAPTO  SWAPUS
-------------------------------------------------------------------------------
global                  -               -     -       -       -       -       -
master                  linux-x64       1  0.20    1.8G   75.9M     0.0     0.0
node001                 linux-x64       1  0.13    1.8G   73.5M     0.0     0.0

[root@master ~]# df -lkh
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvda1       94G   24G   66G  27% /
tmpfs           938M     0  938M   0% /dev/shm

Setup for Node001 shared file system

[root@node001 ~]# df
Filesystem       1K-blocks     Used Available Use% Mounted on
/dev/xvda1        97944232 24297576  68691028  27% /
tmpfs               960320        0    960320   0% /dev/shm
master:/home      97944320 24373504  68615168  27% /home
master:/opt/sge6  97944320 24373504  68615168  27% /opt/sge6
```