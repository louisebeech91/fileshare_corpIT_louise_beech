# CorpIT | File Sharing

## Background and purpose

CorpIT is a fictional company moving away from Microsoft 365 services to gain greater control over its own data. After replacing Windows with Oracle Linux and MicrosoftOffice with LibreOffice, the next step is to replace OneDrive with an internal file-sharing solution hosted on the company's own server.

The purpose of this lab is to apply Linux system skills to build and test out a shared folder that can be accessed by multiple machines. The project involves manual and automated (IAC) NFS set up and Windows access using Samba.

## Tasks and documentation

| Task | Summary | Detailed notes |
| --- | --- | --- |
| **Task 1 – NFS server and clients** | Set up one Linux NFS server and two Linux clients manually. | [Uppgift 1](uppgift1.md) |
| **Task 2 – Vagrant** | Spin up one server and two client VMs using Vagrant. | [Uppgift 2](uppgift2.md) |
| **Task 3 – Ansible (bonus)** | Automate the NFS server and client configuration on the Vagrant VMs and test file sharing. | [Uppgift 3](uppgift3.md) |
| **Task 4 – Samba (bonus)** | Make the same shared folder accessible from the Windows host via Samba and test file creation in both directions. | [Uppgift 4](uppgift4.md) |

## Highlights

**NFS:** One NFS server and two Linux clients share files through a common directory (`/srv/nfs/share` on the server, mounted at `/mnt/nfs/share` on the clients).

![NFS clients and server test files in the NFS share](images/task1_test.png)

**Vagrant and Ansible:** Virtual machines are spun up with Vagrant and configured using Ansible.

![Vagrant up and vagrantfile](images/vagrant_up_status.png)

**Samba:** The Windows host connects to `\\192.168.56.10\share`. Testing confirmed that `from_windows.txt` created in Windows was visible on Linux, and `from_linux.txt` created on a Linux client appeared in Windows.

![Windows File Explorer showing files shared with Linux](images/test_linux.png)

Detailed configuration steps and more screenshots are documented in the linked task notes above.
