# Task 1 - NFS Server and Linux Clients

## Create VMs to act as a NFS server and clients 

1. I cloned my existing VM using VBoxManage in order to get the new ones for the lab.

```bash
VBoxManage clonevm "oracle_linux_DBAD26" --name "nfs_server_dba26" --register
VBoxManage clonevm "oracle_linux_DBAD26" --name "nfs_client1_dba26" --register
VBoxManage clonevm "oracle_linux_DBAD26" --name "nfs_client2_dba26" --register
```
2. Set up ssh from the host by sending in my ssh public key with `ssh-copy-id` and permanently adding the clones to my ssh known hosts in `~/.ssh/config`.
3. Reduced the resources for each clone to `--memory 1024 --cpus 1 --vram 16` with `VBoxManage modifyvm`. Also made the booting into text-only system without graphical login to save CPU and RAM.
```bash
sudo systemctl set-default multi-user.target
```
4. The clones inherit the IP address so they have to be changed manually. I have activated a host-only network adapter in my VM which means I can give each clone their own static IP address (`192.168.56.102`, `.103`, `.104`) with `nmcli`.
```bash
sudo nmcli connection modify hostonly ipv4.method manual ipv4.addresses 192.168.56.xxx/24
sudo nmcli connection up hostonly
```
5. I checked I could `ping` the clones from the host.

## NFS Server Set Up
6. I  installed `nfs-utils` on the server and enabled `nfs-server`.
```bash
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server
```
7. Created `/srv/nfs/share` for the server. I needed to change ownership from root (default) to my user.
```bash
sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share
```
8. To configurate who is allowed to connect to my NFS server, I set up an export file in `/etc/exports`.
```bash
sudo vim /etc/exports
```
In the export file I specified my two NFS clients IP addresses:
```bash
/srv/nfs/share 192.168.56.103(rw,sync,no_subtree_check) /srv/nfs/share 192.168.56.104(rw,sync,no_subtree_check)
```
9. To re-export everything in the file to the server and get the new settings to apply:
```bash
sudo exportfs -ra
```
10. I opened the firewall in order to add the NFS service.
```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload
```

## Clients Mount
11. For both clients I installed `nfs-utils` and created `/mnt/nfs/share`. I connected them to the shared directory by mounting to the server IP and folder:
```bash
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs/share
sudo mount -t nfs <192.168.56.102>:/srv/nfs/share /mnt/nfs/share
```
12. To make the mount permanent, I added this to `/etc/fstab`:
```bash
<192.168.56.102>:/srv/nfs/share  /mnt/nfs/share  nfs  defaults,_netdev  0  0
```

## Group Share
Since only the owner has write permisssion and 777 permission would mean anyone with any account on the server or a client can modify, overwrite or delete other people's files. So instead, I created a shared group for the server and clients.
13. I set up the shared group `nfsusers` in both clients and server:
```bash
sudo groupadd -g 2000 nfsusers
sudo usermod -aG nfsusers $USER
```
14. Inside the server I then set the group to `nfsusers` and gave `775` permission which means owner and group can read, write and enter, while others can only read and enter.
```bash
sudo chgrp -R nfsusers /srv/nfs/share
sudo chmod -R 775 /srv/nfs/share
sudo chmod g+s /srv/nfs/share
```
The `g+s` flag makes new files in the folder automatically gets the `nfsusers` no matter who creates it.

### Test

15. I created a test file on each machine:
```bash
# on the clients
touch /mnt/nfs/share/from_client1.txt     
touch /mnt/nfs/share/from_client2.txt     
# on the server
touch /srv/nfs/share/from_server.txt

# on the clients
ls -l /mnt/nfs/share
# on the server
ls -l /srv/nfs/share
```

They are successfully shared in the `share` directory! 

![Test files with permission and group check](images/task1_test.png)
