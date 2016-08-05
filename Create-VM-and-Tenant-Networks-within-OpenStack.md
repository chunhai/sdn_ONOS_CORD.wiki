The purpose of this page is to show how to create VMs and Tenant Networks within OpenStack.

#1. Create Tenant Network

login OpenStack controller/head node. Create tenant network using command line: (you can also create it using OpenStack GUI)

    ~$ neutron net-create net-A-private                  <<<<< need to include the key word (i.e. private, public, management in the created network name, depending on the network type)
    ~$ neutron subnet-create net-A-private 20.0.1.0/24   <<<<< assign a subnet IP address range to the tenant network

#2. Create Management Network for Managing Tenant

repeat the above steps, but change the network type to management

    ~$ neutron net-create management                
    ~$ neutron subnet-create management 172.27.0.0/24    <<<< notice this management IP address should be the same as in the ONOS-vtn configuration file (network-cfg.json, line 12): localManagementIP  

#3. Create VM Instance in OpenStack GUI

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
    password: ubuntu
    chpasswd: { expire: False }
    ssh_pwauth: True

Then click "launch". It may take a little while to spawn the instance.

#4. Check VM Status

You can log into the VM console by clicking the VM name in OpenStack GUI. The Username and Password of this Ubuntu VM is:

    Username: ubuntu
    Password: ubuntu

The check VM's IP address (ifconfig), you should be able to see a data plane IP address (in the Net-A-Private range) assigned to the VM, as well as a management IP address assigned.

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
    






# DEBUG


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
     



 