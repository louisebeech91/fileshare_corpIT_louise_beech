# Task 1 

## Create VMs to act as a NFS server and clients 

1. I cloned my existing VM using VBoxManage in order to get the new ones for the lab.

```bash
VBoxManage clonevm "oracle_linux_DBAD26" --name "nfs_server_dba26" --register
VBoxManage clonevm "oracle_linux_DBAD26" --name "nfs_client1_dba26" --register
VBoxManage clonevm "oracle_linux_DBAD26" --name "nfs_client2_dba26" --register
```

2. I used VBoxManage to reduce the amount of memory for each VM.

```bash
VBoxManage modifyvm "nfs_server_dba26" --memory 1024
VBoxManage modifyvm "nfs_client1_dba26" --memory 1024
VBoxManage modifyvm "nfs_client2_dba26" --memory 1024
```
