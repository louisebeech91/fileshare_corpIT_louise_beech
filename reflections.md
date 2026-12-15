# Reflections

## Set up 

I first cloned the repo inside my VM, but since Ansible and Vagrant code is run
from the host computer in this lab, I had to clone it on my host instead. This
meant I had to set up a new SSH key on my host computer and upload the public
key to GitHub.

**Take Away:** SSH keys and git settings belong to the machine, not to the
GitHub account, so each computer I push from needs its own key. I also learned
to only share the public key (`.pub`) and never the private one.

## NFS Server Export File

I had two options for the IP address in the export file for the server. A cleaner and simpler version would be to use `192.168.56.0/24` where the `0/24` means it would cover the whole subnet with IPs ending with anything from `.0` to `.255`. It would cover any VM on the host-only network I've been using and if I were to add any more VMs, that would be more convenient since I would not have to add any additional IP addresses in the export file. 
I decided to for the other option which is stricter since it only grants access to my two nfs clients and that is all I need in this case. I have specified the IP addresses of my two nfs clients, separated by a space.
![IP addresses in nfs_server export file](images/nfs_export_file_IP.png)

