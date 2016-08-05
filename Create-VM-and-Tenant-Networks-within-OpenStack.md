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




# DEBUG

If you encounter any error during OpenStack process, you can find logs in several places.
##(a). If it is related to Nova compute node, you can find useful logs on compute node at

     vim /opt/stack/logs/n-cpu.log

##(b). If it is related to the whole system, you can find useful logs on OpenStack head/controller node at

     vim /opt/stack/logs/q-svc.log
     vim /opt/stack/logs/n-cond.log




 