## Installation
1. Install Vagrant : https://www.vagrantup.com/downloads.html
2. git clone https://github.com/C0wnuts/KaliSetupVagrant.git
3. Go inside KaliSetupVagrant directory with cmd
4. Type : ``` vagrant up ``` ; And wait until the deployment is fully completed
5. The first time you connect to the GUI of the VM, run the command : ```dpkg --configure -a --force-confnew```
5. Enjoy

## VMWARE compatibility
**The current vagrant file works with virtualbox. If you are using vmware, replace in the "Vagrantfile" :**

``` config.vm.provider "virtualbox" ``` by ``` config.vm.provider "vmware_desktop" ```

After that you need to setup the vmware plugin ([full documentation](https://www.vagrantup.com/docs/providers/vmware/installation))

* Install vagrant-vmware-desktop plugin ```vagrant plugin install vagrant-vmware-desktop```
* Install vmware license : ```vagrant plugin license vagrant-vmware-desktop ~/license.lic```

## User

The default user can be one of the following (I don't know why sometimes it's one and sometimes it's the other.): 
| login | Password |
|-------|----------|
|  kali |   kali   |
|vagrant|  vagrant |

## Known installation issues

### CrackmapExec
The installation of crackmapexec may sometimes be broken.
If this is the case, type the following commands : 

1. ```pipx ensurepath```

2. ```pipx install crackmapexec --force```

3. ```pipx ensurepath```

Then reopen a new shell

***

### Clipboard bug

Sometimes when the machine is launched, the clipboard shared between the host machine and the VM doesn't work properly. Once the VM is fully launched, just copy a string into the VM to initialize the clipboard of the VM and then copy a string into the host machine to initialize the host machine clipboard. You can now copy/paste informations between the VM and the host machine.
