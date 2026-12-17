# Reflections

## Set up 

I first cloned the repo inside my VM, but since Ansible and Vagrant code is run
from the host computer in this lab, I had to clone it on my host instead. This
meant I had to set up a new SSH key on my host computer and upload the public
key to GitHub.

**Take Away:** SSH keys and git settings belong to the machine, not to the
GitHub account, so each computer I push from needs its own key. I also learned
to only share the public key (`.pub`) and never the private one.

## NFS Server Export File Task 1

I had two options for the IP address in the export file for the server. A cleaner and simpler version would be to use `192.168.56.0/24` where the `0/24` means it would cover the whole subnet with IPs ending with anything from `.0` to `.255`. It would cover any VM on the host-only network I've been using and if I were to add any more VMs, that would be more convenient since I would not have to add any additional IP addresses in the export file. 
I decided to for the other option which is stricter since it only grants access to my two nfs clients and that is all I need in this case. I have specified the IP addresses of my two nfs clients, separated by a space.
![IP addresses in nfs_server export file](images/nfs_export_file_IP.png)

## Ansible Task 3

### `inventory.ini`

I found an issue when pinging my `inventory.ini` to check it. 
```bash
ansible all -i inventory.ini -m ping
```
It came back `UNREACHABLE! Failed to connect to the host via ssh..`
With help of LLM I managed to understand the issue and come up with a soulution:
I copied each VM's private key from my repo into WSL (`~/.ssh/vagrant/`) and changed permission to 600. On my Windows computer, the keys in the repo's `.vagrant` folder show up in WSL with permissions 0777, so ssh refuses them with "UNPROTECTED PRIVATE KEY FILE". Now Ansible uses the copies instead of the relative path to the original key files. In WSL:
```bash
REPO=/mnt/c/Users/louis/Documents/github/fileshare_corpIT/Vagrant
mkdir -p ~/.ssh/vagrant
for vm in nfs-server-iac nfs-client1-iac nfs-client2-iac; do
  cp $REPO/.vagrant/machines/$vm/virtualbox/private_key ~/.ssh/vagrant/$vm
  chmod 600 ~/.ssh/vagrant/$vm
done
```

### How to Define Clients IP

I started off by separating them and putting both clients IP in the `.ini`file: 
```bash
nfs_client1_ip=192.168.56.20
nfs_client2_ip=192.168.56.30
```
But I realised that it was easier to change it to a common ip that would cover both, so I changed it to:
```bash
nfs_client_network=192.168.56.0/24
```

