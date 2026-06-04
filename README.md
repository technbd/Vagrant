## Vagrant:

Vagrant (by HashiCorp) is an open-source tool used to create, configure, and manage reproducible virtual development environments. It allows developers and system administrators to define infrastructure in code and quickly provision virtual machines for development, testing, and lab environments.



### Why Use Vagrant?
- Create consistent environments across multiple systems
- Automate virtual machine provisioning
- Simplify development and testing workflows
- Support Infrastructure as Code (IaC)
- Easily integrate with configuration management tools such as Ansible, Puppet, and Chef



### Vagrant Architecture:

```
+------------------------+
|   Vagrant CLI          |
| vagrant up/ssh/destroy |
+---------+--------------+
          |
          v
+-------------------+
|   Provider        |
| (VirtualBox,      |
| VMware, Hyper-V)  |
+---------+---------+
          |
          v
+-------------------+
|  Virtual Machine  |
+---------+---------+
          |
          v
+-------------------+
| Provisioning      |
| Shell, Ansible,   |
| Puppet, Chef      |
+-------------------+
```



### Key Components:

#### 1. Vagrantfile:
The Vagrantfile is the primary configuration file (written in Ruby DSL) used to define virtual machines and their settings.


#### 2. Box:
A Box is a preconfigured VM image used as the base for creating virtual machines. Popular Boxes:
- generic/rocky8
- generic/rocky9
- ubuntu/focal64
- ubuntu/jammy64
- bento/ubuntu-22.04


#### 3. Providers

Vagrant supports multiple virtualization providers:
- VirtualBox (default)
- VMware Workstation
- Hyper-V
- KVM
- Libvirt



---
---



## Install Vagrant for Windows:

Binary download: 
- `https://releases.hashicorp.com/vagrant/2.4.9/vagrant_2.4.9_windows_amd64.msi`
- `https://releases.hashicorp.com/vagrant-vmware-utility/1.0.24/vagrant-vmware-utility_1.0.24_windows_amd64.msi`


#### Check Hyper-V Feature Status:

_Check Hyper-V feature status: (`CMD`)_
```cmd
DISM /Online /Get-FeatureInfo /FeatureName:Microsoft-Hyper-V


### Output: 
Deployment Image Servicing and Management tool
Version: 10.0.19041.3636

Image Version: 10.0.19045.6466

Feature Information:

Feature Name : Microsoft-Hyper-V
Display Name : Hyper-V Platform
Description : Provides the services that you can use to create and manage virtual machines and their resources.
Restart Required : Possible
State : Disabled

Custom Properties:

(No custom properties found)

The operation completed successfully.
```



_Check Hyper-V feature status: (`PowerShell`)_
```
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V


### Output:
FeatureName      : Microsoft-Hyper-V
DisplayName      : Hyper-V Platform
Description      : Provides the services that you can use to create and manage virtual machines and their resources.
RestartRequired  : Possible
State            : Disabled
CustomProperties :
```


_Check if Hypervisor is Running:_
- True = Hyper-V hypervisor is running.
- False = Hyper-V is not running.

```
Get-CimInstance Win32_ComputerSystem | Select-Object HypervisorPresent


### Output: 
HypervisorPresent
-----------------
            False
```



#### Enable or Disable Hyper-V: (CMD)

```
DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V

DISM /Online /Disable-Feature /FeatureName:Microsoft-Hyper-V
```



_PowerShell for Windows 10:_
```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All

Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
```



### Install plugin: (Optional)

_Installs the `vagrant-vbguest` plugin:_
```
vagrant plugin install vagrant-vbguest
```


```
vagrant plugin list
```


```
vagrant plugin uninstall vagrant-vbguest
```

 


### Add image to your box list:

_Add the box:_
```
vagrant box add generic/rocky8
vagrant box add generic/rocky8 --provider virtualbox


vagrant box add ubuntu/focal64
```


_Check list all Vagrant boxes:_
```
vagrant box list


### Output:
generic/rocky8 (virtualbox, 4.3.12, (amd64))
ubuntu/focal64 (virtualbox, 20240821.0.1)
```


Delete a Vagrant Image (Box):_
```
vagrant box remove generic/rocky8
vagrant box remove ubuntu/focal64
```




### Create a VM:

```
mkdir rocky8-vm
cd rocky8-vm
```


_Creates a Vagrantfile:_
```
vagrant init generic/rocky8
```



### Start the VM:
- You must run `vagrant up` inside a folder with a Vagrantfile

```
vagrant up
```



```
vagrant status
```


_Stop / remove VM:_
```
vagrant halt
```


_Delete the VM:_
```
vagrant destroy
```



### SSH into VM:

```
vagrant ssh
```




---
---




## Install Vagrant for Linux:

```
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo yum -y install vagrant
```


```
lsmod | grep kvm

```




---
---



## Vagrantfile Example:

### Single VM: 

```Ruby
Vagrant.configure("2") do |config|

  config.vm.box = "generic/rocky8"
  config.vm.network "private_network", ip: "192.168.10.193"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
    vb.cpus = 2
  end

end
```


```
vagrant up
vagrant status
vagrant ssh
```


### Multi-VM:

```Ruby
Vagrant.configure("2") do |config|

  # Apply vbguest config globally to all VMs
  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = true
  end

  config.vm.define "master" do |master|
    master.vm.box = "generic/rocky8"
    master.vm.network "private_network", ip: "192.168.10.190"
  end

  config.vm.define "worker1" do |worker|
    worker.vm.box = "generic/rocky8"
    worker.vm.network "private_network", ip: "192.168.10.191"
  end

  config.vm.define "worker2" do |worker|
    worker.vm.box = "generic/rocky8"
    worker.vm.network "private_network", ip: "192.168.10.192"
  end

end
```


Or,

```Ruby
Vagrant.configure("2") do |config|

  # Apply vbguest config globally to all VMs (if installed):
  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
  end

  # Apply VirtualBox settings to all VMs: (Global defaults)
  config.vm.provider "virtualbox" do |vb|
    vb.memory = 2048
    vb.cpus = 2
  end

  # Global /etc/hosts for all VMs
  config.vm.provision "shell", inline: <<-SHELL
    cat > /etc/hosts <<EOF
127.0.0.1       localhost
::1             localhost
192.168.10.190  master
192.168.10.191  worker1
192.168.10.192  worker2
EOF
  SHELL

  config.vm.define "master" do |master|
    master.vm.box = "generic/rocky8"
    master.vm.hostname = "master"
    master.vm.network "private_network", ip: "192.168.10.190"
    master.vm.provider "virtualbox" do |vb|
      vb.memory = 4096
      vb.cpus   = 2
    end
  end

  config.vm.define "worker1" do |worker|
    worker.vm.box = "generic/rocky8"
    worker.vm.hostname = "worker1"
    worker.vm.network "private_network", ip: "192.168.10.191"
  end

  config.vm.define "worker2" do |worker|
    worker.vm.box = "generic/rocky8"
    worker.vm.hostname = "worker2"
    worker.vm.network "private_network", ip: "192.168.10.192"
  end

end
```


```
vagrant up
vagrant status

vagrant ssh master
vagrant ssh worker1
vagrant ssh worker2
```


```
vagrant destroy master --force
```



_Check for running Vagrant processes:_
```
-- Linux/macOS: 
ps aux | grep -E "vagrant|ruby"
kill -9 <PID>


-- Windows (PowerShell): 
Get-Process | Where-Object {$_.ProcessName -match "vagrant|ruby"}
Stop-Process -Id <PID> -Force
```



### Common Commands:

| Command | Description |
| ------- | ----------- |
| `vagrant init <box>` | Create a new Vagrantfile |
| `vagrant up` | Start and provision the VM |
| `vagrant ssh` | SSH into the running VM |
| `vagrant halt` | Shut down the VM |
| `vagrant destroy` | Delete the VM entirely |
| `vagrant status` | Check VM state |
| `vagrant --version` | Check vagrant version |
| `vagrant plugin list` | Check plugin list |
| `vagrant reload` | Restart with new config | 





---
---


### Ref: 
- [Download Vagrant](https://developer.hashicorp.com/vagrant/install)
- [Vagrant docs](https://developer.hashicorp.com/vagrant/docs/installation)
- [Discover Vagrant Boxes](https://portal.cloud.hashicorp.com/vagrant/discover)









