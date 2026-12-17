# Task 4 - File Share to Windows 

I installed and configured Samba on my existing NFS server to allow file sharing between Windows and Linux. 
Shared folder on server: `/srv/nfs/shared`. From Windows: `\\192.168.56.10\share`.

### Installing Samba
1. SSHed into my NFS server: 
```bash 
vagrant ssh nfs-server-iac
```

2. Installed Samba:
```bash
sudo dnf install -y samba samba-client
```

### Password for Samba
3. Created the Samba password for the user `vagrant` (a user that is already part of the group `nfsusers`). This allows the vagrant user to authenticate when accessing the Samba share from Windows. 
´´´bash
sudo smbpasswd -a vagrant
```

### Samba Config
4. Added the share configuration in Samba config file:
```bash
sudo vi /etc/samba/smb.config
# Paste at the end of the file
[share]
    path = /srv/nfs/share
    browseable = yes
    read only = no
    valid users = @nfsusers
    force group = nfsusers
    create mask = 0664
    directory mask = 2775
# Then run this to check for mistakes
testparm
```
The Samba share gives access to the existing NFS shared directory (`path`), it tells us which users may access it (`valid users`), and whether users can write files (`read only`) and any files created will have the group permission (`force group`).

5. Start Samba
```bash
sudo systemctl enable --now smb
systemctl is-active smb
```

### SELinux and Firewall
6. I fist needed to check if the firewalld service was running.
```bash
systemctl is-active firewalld
```
It came back `inactive`.

7. To allow SELinux to share the folder.
```bash
sudo setsebool -P samba_export_all_rw on
```

## Testing Samba from Windows
8. I opened Windows File Explorer and typed in the address bar:
```bash
\\192.168.56.10\share
```
9. Logged in using the `vagrant` user and the password created in step 3.
![Shared directory from Windows](images/test_windows.png)
I was able to access the shared directory successfully!

### Creating a file from Windows
10. In Windows file Explorer I created a text file named `from_windows.txt`

Then checked it was visible on the NFS Linux server: 
![File visible from server](images/test2_task4.png)

It is and the file belongs to the `nfsusers` group.

I also checked the shared directory from the Linux NFS client1:
![File visible from client1](images/test_task4.png)

So the file created from Windows could be accessed from Linux.

### Creating a file from Linux
11. On the Linux NFS client1, I created another file:

```bash
touch /mnt/nfs/share/from_linux.txt
```

I then returned to Windows File Explorer and checked that the file appeared in Windows:
![File visible in windows](images/test_linux.png)

This confirmed that file sharing worked in both directions!


*LLM note: Claude.ai was used to point me in the right direction of the steps for installing, configurating and testing Samba. 
