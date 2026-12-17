# Installing RockyLinux on VMware
## Step 1: VM setup
### Click in the top-left in vmware
```
File
New VMware
```
![vm](img/a.png)
---
### Locate the RockyLinux iso
```
Installer disc image file(iso):
c/ur/file/directory/for/rockylinux.iso
next
```
![vm](img/b.png)
---
### Select OS
```
Linux
Red Hat Enterprise Linux 9 64-bit
```
![vm](img/c.png)
---
### Naming VM
```
VM name: Ansible
Location: c/ur/file/directory/for/defaultvmwaredir
```
![vm](img/d.png)
---
### Disk Capacity
```
Maximum disk size: 40GB
Split virtual disk into multiple files
```
![vm](img/e.png)
---
### Custom the hardware
```
Memory: 8Gb
processors: 2, 2
Network Adapter: NAT
Close
```
![vm](img/f.png)
---
### Click Finish
![vm](img/g.png)
---
### Run it
```
Power on this Virtual Machine
```
### Install Rocky Linux 9.5
![vm](img/h.png)
---
### System Conf
#### Click Installation Destination
![vm](img/i.png)
#### Check the VMware Virtual NVMe Disk
![vm](img/j.png)
---
### User Setting
#### Click Root Password
![vm](img/i.png)
#### Set pass
```
root password: pass
confirm: pass
/ Allow root SSH login with password
```
![vm](img/k.png)
### Wait for the Installation
![vm](img/l.png)
### Click Reboot
![vm](img/m.png)
---
### Run it again
```
localhost login: root
Password: pass
```
![vm](img/n.png)