The purpose of this page is to show how to create and configure VMs and Tenant Networks within OpenStack.

#1. Create Tenant Network

login OpenStack controller/head node. Create tenant network using command line: (you can also create it using OpenStack GUI)

    ~$ neutron net-create net-A-private                  <<<<< need to include the key word (i.e. private, public, management in the created network name, depending on the network type)
    ~$ neutron subnet-create net-A-private 20.0.1.0/24   <<<<< assign a subnet IP address range to the tenant network

#2. Create Management Network for Managing Tenant

repeat the above steps, but change the network type to management

    ~$ neutron net-create management                
    ~$ neutron subnet-create management 172.27.0.0/24    <<<< notice this management IP address should be the same as in the ONOS-vtn configuration file (network-cfg.json, line 12): localManagementIP  

#3. Create VM Instance in OpenStack GUI

First log into OpenStack GUI:

    http://10.155.136.53/dashboard/   <<<< the IP address of your head/controller node

    username: admin
    password: nova


Under Compute/Instance/Launch Instance, you can create a new instance as follows:

![](https://github.com/Chunhai/Documentations/blob/master/Images/OepnStack%20VM%20Instance%20Creation.png)


Before launch, you need to config the following things:

##a. Access and Security Tab

Create a key-pair, which allow the nova-compute host server to log into the to-be-created VM

##b. Networking Tab

Drag the two Tenant networks (e.g. Net-A-Private, Management) into the Selected Networks

##c. Post-Creation Tab

Need to upload a customized script file (e.g. userdata.txt). Select Script Source as "File", then select the userdata.txt file. This script creates password that allows the local host server (the nova compute node) to log in this to-be-create VM.

The content of the userdata is as follows:
    
    #cloud-config
    password: ubuntu           <<<< this will be your password to log into the guest VM
    chpasswd: { expire: False }
    ssh_pwauth: True

Then click "launch". It may take a little while to spawn the instance.

#4. Config VM's Management IP Address

You can log into the VM console by clicking the VM name in OpenStack GUI. The Username and Password of this Ubuntu VM is:

    Username: ubuntu
    Password: ubuntu

To check VM's IP addresses (ifconfig), you should be able to see a data plane IP address (in the Net-A-Private range) assigned to the VM, BUT NOT a management IP address (this is a bug of ONOS/OpenStack interaction). Therefore we need to manually add the management IP address.

Inside of the VM's console from OpenStack GUI:

    ubuntu@vm-1:~$ sudo dhclient eth1  <<< whatever the management interface that does not have IP assigned yet

Then ifconfig, you should be able to see the management IP address assigned. You may also see an error:

    sudo: unable to resolve hostname vm-1

To fix that, you need to modify the hosts file at:

    ubuntu@vm-2:~$ sudo vim /etc/hosts

Then add the following line below the first line of 127.0.0.1 localhost

    127.0.0.1 vm-2

After this, you should no longer see the error and also it runs much faster when you execute any sudo commands. Also with the management IP address set up, you can ssh into the VM using the management IP address.
   

#5. SSH into the VM from the Compute Node Host

Working within the VM console from OpenStack GUI is a pain in the ***, so we would like to ssh into the VM remotely. However, you can only ssh into the VM from the local compute node host.

    server51@OCP-server51:~$ ssh ubuntu@172.27.0.3  <<<< the IP address is the VM's management IP address

### Optional

To allow ssh into the VM without entering password:

1. You need to copy the key-pair-1.pem file which you created at OpenStack GUI (and saved at local laptop Downloads folder) to the nova compute node

    Chengs-MacBook-Pro:~ chengliu$ scp ~/Downloads/key-pair-1.pem server51@10.155.136.51:~/Downloads/

2. Use that key-pair-1.pem when ssh into the VM

    server51@OCP-server51:~$ chmod 600 Downloads/key-pair-1.pem   <<<< set the permission level of key-pair file back to default
    server51@OCP-server51:~$ ssh -i Downloads/key-pair-1.pem ubuntu@172.27.0.3
    
#6. Test-1: Create another VM within the same subnet

We can repeat the above steps and create another VM instance (vm-2) of the same subnet, and ping each other:

    ubuntu@vm-1:~$ ping -I eth0 20.0.1.4    <<<< ping from vm-1 to vm-2, whose data plane IP address is 20.0.1.4 at interface of eth0
    
    PING 20.0.1.4 (20.0.1.4) from 20.0.1.3 eth0: 56(84) bytes of data.
    64 bytes from 20.0.1.4: icmp_seq=1 ttl=64 time=44.3 ms
    64 bytes from 20.0.1.4: icmp_seq=2 ttl=64 time=0.742 ms
    64 bytes from 20.0.1.4: icmp_seq=3 ttl=64 time=0.644 ms

### debug

If you cannot ping from vm-1 to vm-2, try the following to debug:
  
1st first make sure that compute node 1 can ping compute node 2 

    server51@OCP-server51:~$ ping -I br-int 11.0.2.10  <<< using interface br-int to ping 11.0.2.10, the IP of compute node 2

if this cannot work, you may not have the correct route rule added in the routing table of compute node. You can check the routing table of compute node by:

    server51@OCP-server51:~$ netstat -nr

    Kernel IP routing table
    Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
    0.0.0.0         10.155.136.1    0.0.0.0         UG        0 0          0 eth1
    10.155.136.0    0.0.0.0         255.255.255.0   U         0 0          0 eth1
    11.0.1.0        0.0.0.0         255.255.255.0   U         0 0          0 br-int
    11.0.2.0        11.0.1.254      255.255.255.0   UG        0 0          0 br-int
    172.27.0.0      0.0.0.0         255.255.255.0   U         0 0          0 br-int
    192.168.122.0   0.0.0.0         255.255.255.0   U         0 0          0 virbr0
    
Notice you should have a flow entry like 11.0.2.0 to get to the other compute node (i.e. 11.0.2.10). If you do not have it, manually add it by:

    sudo route add -net 11.0.2.0/24 gw 11.0.1.254 dev br-int

Do the same thing from compute node 2's terminal:
    
    sudo route add -net 11.0.1.0/24 gw 11.0.2.254 dev br-int

After this, the two compute nodes should be able to ping each other. 

If nova compute nodes can ping each other, but the VMs inside the compute nodes cannot ping each other, then it is the ONOS-vtn has some issue. First check:

    onos> cordvtn-nodes

to see the status of the two compute nodes. If the status is not incomplete, then push the configuration file usually can fix it. Another useful command to check each node's status is:

    onos> cordvtn-node-check OCP-server51   <<< the name of OCP-server51 is the name of the compute node you see in the cordvtn-nodes command.

Hopefully, after all these, the two VMs can ping each other.

#7. Test-2: Create a VM under different tenant network, and try to ping each other

### a. repeat above steps to create a new VM under different tenant network
 
first create a new tenant network

    ~$ neutron net-create net-B-private                
    ~$ neutron subnet-create net-B-private 30.0.1.0/24 

and then follow the above mentioned steps to create a new instance, set up management IP address, fix the localhost name issue.

Then if you try to ping the previously instantiated VMs at different tenant network (i.e. 20.0.1.0/24), the packet won't get through as we expected.

### b. create dependencies between the two tenant networks that allows the connection in between

TO DO:

###### TO CHECK

The purpose of this optional section is to allow two VMs inside of Nova compute nodes, which belong to different network (subnets) to be able to ping each other. But this assumes you already created VMs and networks within the compute nodes.

We need to create dependency service between two subnets in order to do that. login the onos-vtn VM, run
 
    $ curl -X POST -u karaf:karaf http://127.0.0.1:8181/onos/cordvtn/service-dependency/network-A-ID/network-B-ID/b

replace network-A-ID and network-B-ID with the actual ID number,  which can be found in the OpenStack head/controller node by running:

    $ nova net-list

You can verify if the dependency is created or not by checking ONOS log at onos-vtn active running terminal:

    onos> log:display

Now you should be able to ping between the two tenant networks.


# Next Step: 

So far the VM we just installed does not have Internet access, which we need to install some VNFs (e.g. ntopng) or some package. Next step we need to allow Internet access capabilities to the VM inside the compute nodes. Jump to this page for more information.

https://github.com/Chunhai/Documentations/wiki/How-to-configure-the-VM-so-that-it-can-access-Internet


# DEBUG related

## OpenStack related 
If you encounter any error during OpenStack process, you can find logs in several places.
####(a). If it is related to Nova compute node, you can find useful logs on compute node at

     vim /opt/stack/logs/n-cpu.log

####(b). If it is related to the whole system, you can find useful logs on OpenStack head/controller node at

     vim /opt/stack/logs/q-svc.log
     vim /opt/stack/logs/n-cond.log

## ONOS related
If you encounter error for VM to interact with ONOS-vtn. You can also check logs on ONOS-vtn VM inside of the active ONOS-vtn running console:

     onos> log:display

If there are some errors. You can try to reinstall VTN apps only or to reinstall the whole ONOS-vtn

     cd onos or vtn <<< depending on you want to reinstall VTN only or whole ONOS-vtn
     git branch     <<< check the current branch
     git pull       <<< pull the latest vtn or onos
     mcis           <<< reinstall vtn or onos
     



 