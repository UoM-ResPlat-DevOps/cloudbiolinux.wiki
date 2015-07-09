## Launch an instance

### Via the Dashboard

* Choose image: NeCTAR Official: Ubuntu 14.04 LTS Trusty x86_64
* Choose a flavor that has a big enough ephemeral disk (this will be mounted as /usr/local)
* In Post-Creation tab, enter this as Direct Input. 
```yaml
#cloud-config

system_info:
   default_user:
     name: biolinux
     gecos: Bio Linux

packages:
  - build-essential
  - vim
  - git
  - python-dev
  - python-pip
  - netcdf-bin
  - screen

package_upgrade: true

mounts:
  - [ ephemeral0, /usr/local, auto, "defaults" ]

runcmd:
  - 'pip install fabric paramiko pycrypto ecdsa'
  - 'sudo -u biolinux git clone https://github.com/UoM-ResPlat-DevOps/cloudbiolinux /home/biolinux/cloudbiolinux'

# vim:syntax=yaml
```
* Wait for instance to get launched and built

### Via the command line:

Use the above nova_user_data.cfg as input to --user-data in your ```nova boot``` command. 

## Post instance launch

ssh to the VM with the default user biolinux

Run these commands:

```bash
screen
(hit Enter to acknowledge)
cd ~/cloudbiolinux
fab -f fabfile.py -H localhost install_biolinux
(Ctrl + A + D to detach)
```

Then exit and go get yourself a coffee, the installation will take a while! Feel free to disconnect from the VM, as your installation is running in a screen session. 

Note: the above does a full biolinux installation which is huge. For further custom installations (flavours of biolinux, packages etc.) see the full README on: https://github.com/UoM-ResPlat-DevOps/cloudbiolinux

A while later...

```bash
ssh biolinux@my_vm_ip
screen -ls
```

Might get an output like:

```bash
screen -ls
There is a screen on:
	15134.pts-23.biolinuxvm	(06/07/15 15:43:04)	(Attached)
```

Resume to check:

```bash
screen -r 15134.pts-23.biolinuxvm
```

If successful, you will see something like:

```bash
...
Updating installed gems
Nothing to update
INFO: Cleaning up space from package builds
[localhost] local: sudo http_proxy=$http_proxy https_proxy=$https_proxy  bash -c "rm -rf .cpanm"
[localhost] local: sudo http_proxy=$http_proxy https_proxy=$https_proxy  bash -c "rm -f /var/crash/*"
[localhost] local: rm -f ~/*.dot
[localhost] local: rm -f ~/*.log
INFO: Config end time: 2015-07-08 04:40:55.394231; duration: 0:13:33.970705

Done.
```

If you encounter errors, try running the fab command again:

```bash
fab -f fabfile.py -H localhost install_biolinux
```

As Bio Linux is a big installation, sometimes repositories time out which cause temporary errors, but a couple of runs through tend to clear them up. 