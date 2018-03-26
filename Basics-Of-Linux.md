### **What is OS??**

An operating system (OS) is system software that manages computer hardware and software resources and provides common services for computer programs.It is logical interface between computer hardware and software.

### **Types of OS**

**1)Single user single tasking**

Single-user, single task - As the name implies, this operating system is designed to manage the computer so that one user can effectively do one thing at a time.

eg.dos os

**2)Single user multi-tasking**

Single User, Multi-tasking. You will find this kind of operating system on a personal computer. The operating system is designed mainly with a single user in mind, but it can deal with many applications running at the same time.

eg.Windows 98,windows 7 etc.

**3)Multi user multi-tasking**

Multiuser refers to having more than 1 person able to log into the computer and each person have their own settings (bookmark, desktop, etc) Multitasking is the ability of the computer to do more than 1 thing (program) at a time.

eg.Linux, unix etc.

### **BIOS level to Shell level booting sequence.**

      BIOS.... 
      >>  hard disk (512 bytes)
      >>  MBR(Master Boot Record)-(fedora, linux,windows)
      >>  loading kernel(bash,csh,ksh)
      >>  basics drivers(I/O)>> 
      >>  load terminal                                             
      >>  default enabled servers      

### **File System**              

     /home >> users
     /bin  >> executable can be executed by user
     /sbin >> executable can be executed by system Admin
     /etc  >> configurations files 
     /var  >> database related files,log files
     /proc >> proc is process related area(memory usage , cpu usage....)
     /opt  >> resident for custom version of softwares(java)
     /usr  >> resident for default version of softwares(c c++ python)
     /lib64 >> kernel libraries that binds with the device drivers or application /usr/lib
     /lib  >> 32 bit libraries  for backend compatibility
     /usr/bin >> software application binaries 
     /usr/lib >> software libraries
     /dev  >> device drivers
     /root >>special for home default                              


### **File permissions according to user**

There are three user of one file or folder as below

Owner of file or folder >> Group User >> Other user

### **Default permission for** 

1)File    >> -rw-rw-r-- >> 664

2)Folder  >> drwxrwxr-x >> 775 (Folder should be always executable)

<kbd>![linuxpermission](https://github.com/N-CP/azure/blob/master/UnixPermissions.gif)</kbd>

### **Some basic commands with description**

ls >> listing

ls -la >> list hidden files

ls -ltr >> listing files with permission

pwd >> present working directory

mkdir >> make directory > you can  create folder

cd >> change directory

vi >> create file

cat >> show the content of file

touch  >> create file.

### **What is Absolute and relative Path??**

* **Relative Path** - 




