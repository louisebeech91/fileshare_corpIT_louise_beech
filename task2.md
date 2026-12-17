# Task 2 - Vagrant

## Vagrant 
Fast and easy way to spin up VMs using code (IAC). The VMs are run in VirtualBox like in task 1 but this is a more automated approach - whole set up in one file and start up with `vagrant up`.
 
## Set Up
1. Started off by opening the repo folder in VS Code, created a vagrant folder in my repo and in that folder I run `vagrant init` to create my Vagrantfile. 

## Vagrantfile
2. Here is where I describe the VMs I want to spin up. 

```ruby
Vagrant.configure("2") do |config|
    config.vm.box = "oraclelinux/10"
    config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10.json"
    config.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
    end
```
The first block specifies config format version 2, the Vagrant box used and url where the box can be downloaded if it's not stored locally. I'm using Oracle Linux 10 on a Windows computer, boxes can be found here: [Oracle Linux Vagrant Boxes](https://yum.oracle.com/boxes/).
I'm using VirtualBox as the provider for my VMs, they will all be set up with 1024 MB RAM and 1 CPU. 

```ruby
    config.vm.synced_folder ".", "/vagrant", disabled: true
```
By default Vagrant creates a shared folder between VMs and the host, but in this case it's disabled since we in this lab are sharing files through NFS. It also keeps the VMs isolated and avoids problems with the automatic share. 

```ruby
    config.vm.define "nfs-server-iac" do |s|
        s.vm.hostname = "nfs-server-iac"
        s.vm.network "private_network", ip: "192.168.56.10"
    end
    config.vm.define "nfs-client1-iac" do |s|
        s.vm.hostname = "nfs-client1-iac"
        s.vm.network "private_network", ip: "192.168.56.20"
    end
    config.vm.define "nfs-client2-iac" do |s|
        s.vm.hostname = "nfs-client2-iac"
        s.vm.network "private_network", ip: "192.168.56.30"
    end
end
```
Next the three VMs are defined with name, hostname and network. I have given them static IP addresses `192.168.56.10`, `.20`, `.30`. Private_network means that the VMs can communicate with each other and the host but not directly access the internet. 

3. To check the file before spinning it up, I ran `vagrant validate`, then spun it up with `vagrant up`.

![Vagrant up/status](images/vagrant_up_status.png)

4. Now my VMs were up and running, I was able to `ssh` into them and also ping them from my `host` with no packages lost. 

![Ping test from host](images/task2_ping.png)


*LLM note: Claude.ai was used to help understand parts of the class Vagrantfile.*

