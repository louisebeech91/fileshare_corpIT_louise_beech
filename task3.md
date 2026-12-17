### Task 3 - Ansible 

## Anisble 
Is a tool to configurate and manage servers and apps. In this lab I'm using it to configurate the VMs created with Vagrant in task 2. The `.ini` file specify variables that the `.yml` file (playbook) refers to in the instructions/tasks for the configuration. Ansible connects over SSH to apply them.
 
## Set up 
1. Started off by opening the repo folder in VS Code, created a directory for `ansible` in my repo, where I then created a `inventory.ini` file. 

2. I made copies of the VM's private keys from my repo into WSL and set permission to `600`:
```bash
REPO=/mnt/c/Users/louis/Documents/github/fileshare_corpIT/Vagrant
mkdir -p ~/.ssh/vagrant
for vm in nfs-server-iac nfs-client1-iac nfs-client2-iac; do
  cp $REPO/.vagrant/machines/$vm/virtualbox/private_key ~/.ssh/vagrant/$vm
  chmod 600 ~/.ssh/vagrant/$vm
done
```

3. In the `inventory.ini` file I could use the absolute paths to the copied private key files. In this file the variables are specified that the `.yml` file will use to execute tasks. 
```ini
[nfs_server]
nfs-server-iac ansible_host=192.168.56.10 ansible_ssh_private_key_file=~/.ssh/vagrant/nfs-server-iac
[nfs_clients]
nfs-client1-iac ansible_host=192.168.56.20 ansible_ssh_private_key_file=~/.ssh/vagrant/nfs-client1-iac
nfs-client2-iac ansible_host=192.168.56.30 ansible_ssh_private_key_file=~/.ssh/vagrant/nfs-client2-iac
[all:vars]
ansible_user=vagrant
ansible_ssh_common_args='-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null'
nfs_server_ip=192.168.56.10
nfs_client1_ip=192.168.56.20
nfs_client2_ip=192.168.56.30
nfs_export_path=/srv/nfs/share
nfs_mount_path=/mnt/nfs/share
nfs_gid=2000
nfs_group=nfsusers
```

4. Then I created the `nfs.yml` that contain tasks that will configurate the VMs with the same result as was manually done in task 1. 
```yaml
---
- name: Configure NFS server
  hosts: nfs_server
  become: true
  tasks:
    - name: Install NFS utilities
      ansible.builtin.dnf:
        name: 
          - nfs-utils
          - acl 
        state: present 
  
    - name: Create NFS shared group
      ansible.builtin.group:
        name: "{{ nfs_group }}"
        gid: "{{ nfs_gid }}"
        state: present
            
    - name: Add vagrant user to the shared group
      ansible.builtin.user:
        name: "{{ ansible_user }}"
        groups: "{{ nfs_group }}"
        append: true


    - name: Create export directory
      ansible.builtin.file:
        path: "{{ nfs_export_path }}"
        state: directory
        owner: root
        group: "{{ nfs_group }}"
        mode: "2770" 

    - name: Group rwx ACL on export directory
      ansible.posix.acl:
        path: "{{ nfs_export_path }}"
        entity: "{{ nfs_group }}"
        etype: group
        permissions: rwx
        state: present 
    
    - name: Default ACL for files/dirs to inherit group rwx
      ansible.posix.acl:
        path: "{{ nfs_export_path }}"
        entity: "{{ nfs_group }}"
        etype: group
        permissions: rwx
        default: true
        state: present

    - name: Configure /etc/exports
      ansible.builtin.lineinfile: 
        path: /etc/exports
        line: "{{ nfs_export_path }} {{ nfs_client_network }}(rw,sync,no_subtree_check)"
        create: true 
      notify: Re-export shares 

    - name: Enable and start NFS server
      ansible.builtin.service:
        name: nfs-server
        state: started
        enabled: true

    - name: Check if firewalld is active
      ansible.builtin.command: systemctl is-active firewalld
      register: firewalld_state 
      changed_when: false 
      failed_when: false 

    - name: Open NFS in firewalld
      ansible.posix.firewalld:
        service: nfs 
        permanent: true
        immediate: true
        state: enabled
      when: firewalld_state.stdout == "active" 

  handlers:
    - name: Re-export shares
      ansible.builtin.command: exportfs -ra

- name: Configure NFS clients
  hosts: nfs_clients
  become: true
  tasks:
    - name: Install NFS utilities
      ansible.builtin.dnf:
        name: nfs-utils
        state: present

    - name: Create mount point
      ansible.builtin.file:
        path: "{{ nfs_mount_path }}"
        state: directory

    - name: Mount NFS share (and persist in fstab)
      ansible.posix.mount:
        src: "{{ nfs_server_ip }}:{{ nfs_export_path }}"
        path: "{{ nfs_mount_path }}"
        fstype: nfs
        opts: defaults,_netdev
        state: mounted

    - name: Create NFS shared group (same GID as server)
      ansible.builtin.group:
        name: "{{ nfs_group }}"
        gid: "{{ nfs_gid }}"
        state: present

    - name: Add vagrant user to the shared group
      ansible.builtin.user:
        name: "{{ ansible_user }}"
        groups: "{{ nfs_group }}"
        append: true
```

5. To complete my Ansible playbook, I ran this in my WSL (Ubuntu):
```bash
ansible-playbook -i inventory.ini nfs.yml
```

6. Then checked it had worked successfully from my server: 
```bash
echo -e '#!/usr/bin/env bash\necho hello from server' > hello
```
And from my clients: 
```bash 
echo -e '\necho hello from client1' >> hello 
echo -e '\necho hello from client2' >> hello 
```
![Test 'cat hello' Ansible](images/cat_hello_task3.png)


*LLM note: I used Claude.ai help understand the issue with ssh rejecting the private key on my Windows computer. It suggested the workaround of copying the keys into WSL and `chmod 600`.*
