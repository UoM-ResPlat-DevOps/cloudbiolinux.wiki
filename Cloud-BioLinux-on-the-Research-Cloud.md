## Launch an instance

### Via the Dashboard

* Choose image: NeCTAR Official: Ubuntu 14.04 LTS Trusty x86_64
* Choose a flavor that has a big enough ephemeral disk (this will be mounted as /usr/local)
* In Post-Creation tab, enter the content of [this file](https://github.com/UoM-ResPlat-DevOps/cloudbiolinux/blob/master/nova_user_data.cfg) as Direct Input. 
* Wait for instance to get launched and built

## Post instance launch

ssh to the VM with the default user biolinux

Run these commands:

```bash
screen
(hit Enter to acknowledge)
cd ~/cloudbiolinux
fab -f fabfile.py -H localhost install_biolinux
```

Then exit and go get yourself a coffee, the installation will take a while! Feel free to disconnect from the VM, as your installation is running in a screen session. 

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