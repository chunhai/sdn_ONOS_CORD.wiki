I am deploying multinodes CORD-POD (1 head node and 2 compute nodes) with hardware fabric, still struggling. May update anytime.

![Structure](https://github.com/Chunhai/Documentations/blob/master/Images/VTN.jpg)

#Controller Node (or Head Node)
##1. Install Ubuntu-14.04.4-server & Configure IP address
This is beyond the scope of this file, please refer to other materials to install properly.
The IP address (to be clear, this is control plane ip) in my case is:

    ip: 10.155.136.40
    networkmask: 255.255.255.0
    gateway: 10.155.136.1
    DNS servers: 4.2.2.2 4.2.2.4


##2. Install Dependencies
    $ sudo apt-get update
    $ sudo apt-get install -y vim virtualbox openssh-server git
The reason to install virtualbox is: in this practice, we install ONOS-vtn, ONOS-sr, and XOS as VMs running on top of virtualbox inside of this head/controller node. 

If you need ssh from remote host, it's better to login without password.Please refer [LINK](http://www.linuxproblem.org/art_9.html)

##3. Install Network-ONOS plugin for OpenStack
    $ git clone https://github.com/openstack/networking-onos.git
    $ cd networking-onos
    $ sudo apt-get install python-setuptools
    $ sudo python setup.py install
Edit conf_onos.ini in networking-onos/etc/conf_onos.ini

Notice that the ip address below is the address of ONOS VM which runs the ONOS-vtn app. Pay attention to uncomment the # before url_path, username, and password

    # Configuration options for ONOS ML2 Mechanism driver
    [onos]
    # (StrOpt) ONOS ReST interface URL. This is a mandatory field.
    url_path = http://onos-vtn-VM-ip-addr:8181/onos/cordvtn
    # (StrOpt) Username for authentication. This is a mandatory field.
    username = karaf
    # (StrOpt) Password for authentication. This is a mandatory field.
    password = karaf

##4. Install Openstack with DevStack
    $ cd
    $ git clone https://git.openstack.org/openstack-dev/devstack -b stable/liberty
    $ cp devstack/samples/local.conf devstack/
Edit the local.conf and replace everything in the original file with the following. Also pay attention to the <<<<<<< marks, which means you need to change it in the file

    [[local|localrc]]
    HOST_IP=10.155.136.40                 <<<<<<<<<<CHANGE all the IP ADDRESSES to CONTROLLER NODE SERVER IP
    SERVICE_HOST=10.155.136.40
    RABBIT_HOST=10.155.136.40
    DATABASE_HOST=10.155.136.40
    Q_HOST=10.155.136.40
     
    ADMIN_PASSWORD=nova
    DATABASE_PASSWORD=$ADMIN_PASSWORD
    RABBIT_PASSWORD=$ADMIN_PASSWORD
    SERVICE_PASSWORD=$ADMIN_PASSWORD
    SERVICE_TOKEN=$ADMIN_PASSWORD
 
    DATABASE_TYPE=mysql
 
    # Log
    SCREEN_LOGDIR=/opt/stack/logs/screen
 
    # Images
    IMAGE_URLS="http://cloud-images.ubuntu.com/releases/14.04/release/ubuntu-14.04-server-cloudimg-amd64.tar.gz,http://www.planet-lab.org/cord/trusty-server-multi-nic.img"
    FORCE_CONFIG_DRIVE=True
 
    # Networks
    Q_ML2_TENANT_NETWORK_TYPE=vxlan
    Q_ML2_PLUGIN_MECHANISM_DRIVERS=onos_ml2
    Q_PLUGIN_EXTRA_CONF_PATH=/home/server10/networking-onos/etc    <<<<<<<<<<<<<<CHANGE server10 to your username, you can find it out by typing "pwd" inside the networking-ones/etc folder
    Q_PLUGIN_EXTRA_CONF_FILES=(conf_onos.ini)
    NEUTRON_CREATE_INITIAL_NETWORKS=False
 
    # Services
    enable_service q-svc
    disable_service n-net
    disable_service n-cpu
    disable_service tempest
    disable_service c-sch
    disable_service c-api
    disable_service c-vol
 
    # Branches
    GLANCE_BRANCH=stable/liberty
    HORIZON_BRANCH=stable/liberty
    KEYSTONE_BRANCH=stable/liberty
    NEUTRON_BRANCH=stable/liberty
    NOVA_BRANCH=stable/liberty
Install OpenStack (it takes a while, about 30mins)

    $ cd devstack
    $ ./stack.sh

keep the ssh session open, otherwise it cannot finish the installation. If it happens, run ./uninstall.sh and also ./clean.sh, then try ./stack.sh again.

# Compute Node
##1. Install Ubuntu-14.04.4-server & Configure IP addresses
This is beyond the scope of this file, please refer to other materials to install properly.
The IP addresses in my case are:

    ip: 10.155.136.39
    networkmask: 255.255.255.0
    gateway: 10.155.136.1
    DNS server: 4.2.2.2 4.2.2.4
and

    ip: 10.155.136.38
    networkmask: 255.255.255.0
    gateway: 10.155.136.1
    DNS server: 4.2.2.2 4.2.2.4

##2. Install OpenStack with DevStack
This is the same as installation on controller node, directly jump to Step 4 of previous section (skip Step 1-3, since we do not need to install ONOS plugin on compute node), but with different local.conf file

    [[local|localrc]]
    HOST_IP=10.155.136.38  <-- local IP
    SERVICE_HOST=10.155.136.40  <-- controller IP, must be reachable from your test browser for console access from Horizon
    RABBIT_HOST=10.155.136.40
    DATABASE_HOST=10.155.136.40
 
    ADMIN_PASSWORD=nova
    DATABASE_PASSWORD=$ADMIN_PASSWORD
    RABBIT_PASSWORD=$ADMIN_PASSWORD
    SERVICE_PASSWORD=$ADMIN_PASSWORD
    SERVICE_TOKEN=$ADMIN_PASSWORD
 
    DATABASE_TYPE=mysql
 
    NOVA_VNC_ENABLED=True
    VNCSERVER_PROXYCLIENT_ADDRESS=$HOST_IP
    VNCSERVER_LISTEN=$HOST_IP
 
    LIBVIRT_TYPE=kvm
    # Log
    SCREEN_LOGDIR=/opt/stack/logs/screen
 
    # Services
    ENABLED_SERVICES=n-cpu,neutron
 
    # Branches
    NOVA_BRANCH=stable/liberty
    KEYSTONE_BRANCH=stable/liberty
    NEUTRON_BRANCH=stable/liberty

Install OpenStack (it takes a while, less than the head node, but still roughly 10mins)

    $ cd devstack
    $ ./stack.sh

keep the ssh session open, otherwise it cannot finish the installation. If it happens, run ./uninstall.sh and also ./clean.sh, then try ./stack.sh again.

##3. Install and Configure OVS
The official document suggests to install 2.3.0 or later. However, it seems that 2.3.* only support lower Linux kernel, so I installed 2.4.0.

    cd 
    $ sudo apt-get install build-essential fakeroot
    $ wget http://openvswitch.org/releases/openvswitch-2.4.0.tar.gz
    $ tar zxvf openvswitch-2.4.0.tar.gz 
    $ sudo apt-get install debhelper autoconf automake libssl-dev bzip2 openssl graphviz python-all procps python-qt4 python-zopeinterface python-twisted-conch libtool
The above dependencies installation depend on the OVS version you are installing. You should check the build dependencies listed under "Build-Depends:" near the top of debian/control.

Install ovs, it takes a while to run the fakeroot debian/rules binary command (~20mins)

    $ cd openvswitch-2.4.0/
    $ fakeroot debian/rules binary
    $ cd ..
    $ sudo dpkg -i openvswitch-datapath-dkms_2.4.0-1_all.deb 
    $ sudo dpkg -i openvswitch-common_2.4.0-1_amd64.deb
    $ sudo dpkg -i openvswitch-switch_2.4.0-1_amd64.deb 
Add the following line to the ovs-ctl file at /usr/share/openvswitch/scripts/ovs-ctl, 

    $ cd / 
    $ sudo vim /usr/share/openvswitch/scripts/ovs-ctl

right after "set ovsdb-server "$DB_FILE" line (line 190). 

    set "$@" --remote=ptcp:6640

You need to restart the openvswitch-switch service 

    sudo service openvswitch-switch restart

Check to see port "6640" is in listening state.

    $ netstat -ntl
    Active Internet connections (only servers)
    Proto Recv-Q Send-Q Local Address           Foreign Address         State
    tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN
    tcp        0      0 0.0.0.0:6640            0.0.0.0:*               LISTEN
    tcp6       0      0 :::22
Check version

    $ sudo ovs-vsctl show
    cedbbc0a-f9a4-4d30-a3ff-ef9afa813efb
        ovs_version: "2.4.0"


Notice: repeat the same process for all compute nodes


############## Notice:  ###############
Make sure that the ONOS-vtn VM/node can SSH to compute nodes WITHOUT key. Basically, we need to allow ONOS-vtn VM to SSH into the TWO compute nodes (as both user and root) as well as THE HEAD/CONTROLLER node (as both user and root) without ssh key. 

(1) As a user, quite straightforward, just follow this link: http://www.linuxproblem.org/art_9.html
(2) As root, follow this:

first login the server as a normal user in order to set up for remote SSH without key (root mode), modify the config file at /etc/ssh/sshd_config

    sudo vim /etc/ssh/sshd_config

At Line 28, comment: PermitRootLogin without-password, then add a new line below: PermitRootLogin yes

    #PermitRootLogin without-password
    PermitRootLogin yes

then create a login password for root: 

    sudo passwd

enter a password you would like to use ("server" in my case). Then restart the ssh service
    
    sudo service ssh restart

then follow the same process as the user mode set up in the (1), except changing login user as root.
Repeat this step for all compute nodes as well as the head/controller node



############## Optional
From here to the end of this section is Optional for now, VTN app may create them automatically later. Repeat the process for all compute node.

If there is no br-int by default, create it manually:
    
    $ sudo ovs-vsctl add-br br-int

Set controller ip for the ovs bridge:

    $ sudo ovs-vsctl set-controller br-int tcp: 10.155.131.126   <<<<< ONOS-vtn VM IP
If br-int is not up,

    $ sudo ip set link br-int up



#ONOS-vtn Installation and Settings

##1. Install and activate ONOS-vtn app

Log into the ONOS-vtn VM. Manually install and activate org.opencord.config and org.opencord.vtn. Firstly, you need to git these two projects from [OPENCORD](https://gerrit.opencord.org/#/admin/projects/) (click config and vtn links, and run the both git clone commands shown on the top)

    cd 
    ~$ git clone https://gerrit.opencord.org/config
    ~$ git clone https://gerrit.opencord.org/vtn

Then get in each of the two folders (config and vtn), and run the mcid command.

    mcis

repeat this command running inside of the vtn folder. 

In your cell file (under ~/onos/tools/test/cells, vim test), activate the following apps (then run cell test). Or directly run the following command:

    export ONOS_APPS="drivers,drivers.ovsdb,openflow-base,lldpprovider"

Then start ONOS. (because the following two onos-app install commands need to be installed while ONOS is running)

    ok clean 

Then open a new terminal ssh into the ONOS-vtn VM, then run the following to install the two ONOS/OpenCord apps (you can also do this through ONOS GUI assuming you already git clone the .oar files). (Note: for ONOS-sr, we do not need to manually install sr app because it is already included. However, for vtn, it is outside of default onos app, so we need to manually install)

    $ onos-app 127.0.0.1 install config/target/cord-config-1.1-SNAPSHOT.oar
    $ onos-app 127.0.0.1 install vtn/target/vtn-1.1-SNAPSHOT.oar
    $ onos-app 127.0.0.1 activate org.opencord.vtn

Notice: everytime you run ONOS-vtn (okey clean), you need to run the above vtn app install and activate command.

After activation, you should be able to see the vtn app installed in the ONOS-vtn GUI application tab

##2. Edit ONOS-vtn configuration file
Edit network-cfg.json under Applications/config/, if it does not exist, create one. You may also need to be familiar with segmentrouting cfg file before start.

BTW, at this point, the OpenStack GUI should be able to see the two compute nodes. Because we will need to get the compute node host name from the GUI. If you cannot see the compute nodes, uninstall openstack on the compute nodes () and reinstall openstack on the compute node.

    {
        "apps" : {
            "org.opencord.vtn" : {
                "cordvtn" : {
                    "privateGatewayMac" : "00:00:00:00:00:01",    <<for VM to access to the Internet, leave it alone.
                    "publicGateways" : [
                        {
                            "gatewayIp" : "10.141.192.158",       <<WTF, leave it alone.
                            "gatewayMac" : "a4:23:05:34:56:78"    <<WTF, leave it alone.
                        }
                    ],
                    "localManagementIp" : "172.27.0.1/24",        <<VMs control network, leave it alone.
                    "ovsdbPort" : "6640",
                    "ssh" : {
                        "sshPort" : "22",
                        "sshUser" : "root",                    << change it to root
                        "sshKeyFile" : "~/.ssh/id_rsa"         << Change it to your path, default should be fine
                    },
                    "openstack" : {
                        "endpoint" : "http://10.243.139.46:5000/v2.0/",   << OpenStack Head/Controller IP
                        "tenant" : "admin",
                        "user" : "admin",
                        "password" : "nova"
                    },
                    "xos" : {
                        "endpoint" : "http://10.155.136.41:80",  << XOS IP, set later
                        "user" : "padmin@vicci.org",             << Default xos user name, LIA
                        "password" : "letmein"                   << Default dos password, LIA
                    },
                    "nodes" : [
                        {
                            "hostname" : "server8-PowerEdge-R730",   << hostname of compute node1, check OpenStack GUI
                            "hostManagementIp" : "10.155.136.38/24", << Compute node1 IP
                            "dataPlaneIp" : "11.0.1.10/24",          << IP of dataPlaneInterface
                            "dataPlaneIntf" : "eth1",                << Interface that is connected with the fabric network (dataPlaneInterface)
                            "bridgeId" : "of:0000000000000001"       << OVS bridge ID
                         },
                         {
                            "hostname" : "server9-PowerEdge-R730",   << Check the hostname of compute node2
                            "hostManagementIp" : "10.155.136.39/24", << Compute node2 IP
                            "dataPlaneIp" : "11.0.2.10/24",         << IP of dataPlaneInterface
                            "dataPlaneIntf" : "eth1",                <<  Interface that is connected with the fabric network (dataPlaneInterface)
                            "bridgeId" : "of:0000000000000002"       << OVS bridge ID
                         }
                    ]
                }
            }
        }
    }

After editing, run

    ~/Applications/config$ onos-netcfg 127.0.0.1 network-cfg.son

Manually configure the OVS controller to be ONOS-vtn VM (if ONOS-vtn has not done it so automatically).

First check which OVS controller the OVS is attached to:

    server51@OCP-server51:~$ sudo ovs-vsctl show

    33e91aed-27e7-4cd1-91c5-a073f48c8735
    Bridge br-int
        Controller "tcp:10.155.136.57:6653"   <<<<< should be your ONOS-vtn VM's IP address
            is_connected: true
        fail_mode: secure
        Port "eth2"
            Interface "eth2"
        Port vxlan
            Interface vxlan
                type: vxlan
                options: {key=flow, remote_ip=flow}
        Port br-int
            Interface br-int
    ovs_version: "2.4.0"

If the OVS controller is not correct, you need to follow the DEBUG section below to manually set the OVS controller:

    server51@OCP-server51:~$ sudo ovs-vsctl set-controller br-int tcp:10.155.136.57:6653  <<< change the IP address to your ONOS-vtn VM IP address   


### Check ONOS-vtn Status

You need to manually add dataplane interface and IP address to the compute nodes, when you set up the fabric and install the ONOS-sr. If you have not done so, please refer to this link to have ONOS-sr set up and running first . [LINK] (https://github.com/Chunhai/Documentations/wiki/Deployment-of-Segment-Routing-with-hardware-switches)

Then run the following command in the actively running ONOS-vtn controller terminal to see the status:

     onos> cordvtn-nodes
     hostname=OCP-server51, hostMgmtIp=10.155.136.51/24, dpIp=11.0.1.10/24, br-int=of:0000000000000001, dpIntf=eth2, init=COMPLETE
     hostname=OCP-server52, hostMgmtIp=10.155.136.52/24, dpIp=11.0.2.10/24, br-int=of:0000000000000002, dpIntf=eth2, init=COMPLETE
     Total 2 nodes

The init status of the two compute nodes should be COMPLETE after we set the dataplane ip of the compute nodes. 

Also, if you log in OpenStack GUI, you should see the status of the two nova-compute nodes should be UP.

Notice: in order to ping from one OVS bridge to another server, do not forget to manually change the interface in the manual static routes in the compute nodes. (change the interface to be br-int, since eth2 has been replaced.)

    login compute 1 (i.e. dataplane IP 11.0.1.10) 
    sudo route add -net 11.0.2.0/24 gw 11.0.1.254 dev br-int   

    login compute 2 (i.e. dataplane IP 11.0.2.10) 
    sudo route add -net 11.0.1.0/24 gw 11.0.2.254 dev br-int

Now you should be able to ping from one br-int to the other server going through ONOS-vtn and ONOS-sr fabric.

    server51@OCP-server51:~$ ping -I br-int 11.0.2.10

    PING 11.0.2.10 (11.0.2.10) from 11.0.1.10 br-int: 56(84) bytes of data.
    64 bytes from 11.0.2.10: icmp_seq=1 ttl=61 time=0.924 ms
    64 bytes from 11.0.2.10: icmp_seq=2 ttl=61 time=0.145 ms
    64 bytes from 11.0.2.10: icmp_seq=3 ttl=61 time=0.136 ms

##### Next Step:

   Create VMs and Networks in OpenStack Nova Nodes

### Debug

if your OpenStack nova-compute nodes status in OpenStack GUI are shown as down, you can try to rejoin these nodes by

    server52@OCP-server52:~/devstack$ ./rejoin-stack.sh

If it does not work, then try unstack, clean, then reinstall the OpenStack on these compute nodes

    server52@OCP-server52:~/devstack$ ./unstack.sh
    server52@OCP-server52:~/devstack$ ./clean.sh
    server52@OCP-server52:~/devstack$ ./stack.sh   <<<< takes about 10mins to install

After you re-install OpenStack on compute nodes, you need to re-set the ovs controller to the br-int within the node.

    server51@OCP-server51:~$ sudo ovs-vsctl set-controller br-int tcp:10.155.136.57:6653  <<< change the IP address to your ONOS-vtn VM IP address

Then you can verify the OVS controller is correctly attached by:

    server51@OCP-server51:~$ sudo ovs-vsctl show

    33e91aed-27e7-4cd1-91c5-a073f48c8735
    Bridge br-int
        Controller "tcp:10.155.136.57:6653"
            is_connected: true
        fail_mode: secure
        Port "eth2"
            Interface "eth2"
        Port vxlan
            Interface vxlan
                type: vxlan
                options: {key=flow, remote_ip=flow}
        Port br-int
            Interface br-int
    ovs_version: "2.4.0"
    
Then go back to ONOS-vtn active running terminal, and check the status of the two nodes:

    onos> cordvtn-nodes

    hostname=OCP-server51, hostMgmtIp=10.155.136.51/24, dpIp=11.0.1.10/24, br-int=of:0000000000000001, dpIntf=eth2, init=COMPLETE
    hostname=OCP-server52, hostMgmtIp=10.155.136.52/24, dpIp=11.0.2.10/24, br-int=of:0000000000000002, dpIntf=eth2, init=COMPLETE
    Total 2 nodes

Also you can check the individual compute node's status by:

    onos> cordvtn-node-check OCP-server51

    Current state : COMPLETE
    br-int created and connected to ONOS : OK (of:0000000000000001)
    VXLAN interface added to br-int : OK
    Data plane interface is added to br-int and enabled : OK (eth2)
    IP flushed from data plane interface : OK (eth2)
    Data plane IP added to br-int : OK (11.0.1.10/24)
    Local management IP added to br-int : OK (172.27.0.1/24)

    [DEBUG]
    of:0000000000000001 available=true driver=ovs {managementAddress=10.155.136.51, protocol=OF_13, channelId=10.155.136.51:43310}
    port=LOCAL state=enabled {portName=br-int, portMac=7c:fe:90:bf:a1:30}
    port=1 state=enabled {portName=vxlan, portMac=b2:21:a5:f1:59:64}
    port=2 state=enabled {portName=eth2, portMac=7c:fe:90:bf:a1:30}

This should complete the onos-vtn set up, and you should be able to do the ping test from one OVS to another server, as shown in the section above.

###### Optional

The purpose of this optional section is to allow two VMs inside of Nova compute nodes, which belong to different network (subnets) to be able to ping each other. But this assumes you already created VMs and networks within the compute nodes.

We need to create dependency service between two subnets in order to do that.
 
    $ curl -X POST -u karaf:karaf http://127.0.0.1:8181/onos/cordvtn/service-dependency/network-A-ID/network-B-ID/b

network-A-ID and network-B-ID can be found in OpenStack by running:

    $ nova net-list

#XOS Setting
I installed XOS in a VirtualBox in the same server with Controller Node.
##1. Install Ubuntu-14.04.4-server & Configure IP address
The disk space is suggested to set larger than 32GB. I set the vm network interface as bridged networking and attached it to eth0 (which is the ip interface of controller node), and the ip address is set as following:

    ip: 10.155.136.41
    networkmask: 255.255.255.0
    gateway: 10.155.136.1

##2. Install Dependencies
    $ sudo -i     << Better do all the flowing operations under root
    $ apt-get update
    $ apt-get install -y vim virtualbox openssh-server httpie python-setuptools git python-pip
    $ pip install --upgrade httpie
    $ apt-get install -y python-keystoneclient python-novaclient python-glanceclient python-neutronclient
    $ curl -L https://github.com/docker/machine/releases/download/v0.7.0/docker-machine-`uname -s`-`uname -m` > /usr/local/bin/docker-machine && chmod +x /usr/local/bin/docker-machine

##3. XOS Setup
### Install XOS
    $ git clone https://gerrit.opencord.org/xos
    $ cd xos
    $ git checkout e582c709f0ebbca1fd6e1017f167f70f727e9dd9      <<<<<<< This is the only version I test
    $ cd xos/xos/configurations/cord-pod/
Edit admin-openrc.sh as following:

    export OS_TENANT_NAME=admin
    export OS_USERNAME=admin
    export OS_PASSWORD=nova
    export OS_AUTH_URL=http://10.155.136.40:35357/v2.0  <<<OpenStack controller IP

Copy the SSH keys to this folder

    root@xos:~/xos/xos/configurations/cord-pod$ cp ~/.ssh/id_rsa ~/xos/xos/configurations/cord-pod/
    root@xos:~/xos/xos/configurations/cord-pod$ cp ~/.ssh/id_rsa.pub ~/xos/xos/configurations/cord-pod/
If id_rsa and id_rsa.pub don't exist, create them by the following command. Don't do anything in the middle just click "enter" .

    root@xos:~/xos/xos/configurations/cord-pod$ ssh-keygen -t rsa
Run make. Make sure you are under ~/xos/xos/configurations/cord-pod/

    root@xos:~/xos/xos/configurations/cord-pod$ make

Don't worry if there are some errors. It's because it downloaded the latest docker images, which we don't want. In this case, firstly delete the images ($ docker rmi ***) that were alreadly downloaded except xosproject/xos-postgres. Then, let's download the following image:

    $ docker pull xosproject/xos-synchronizer-openstack@sha256:314087492275871f417652217f06d69cd5713650429846f434d85e853d17f863
    $ docker pull xosproject/xos@sha256:6a3a4c457b206d7c509f40e68052e6da1be0d02569aedb2a7a48eeeda2329139
    $ docker pull xosproject/xos-synchronizer-onboarding@sha256:3f59367eded99d523b0258b883d5d5419c275cb97a82afd5bcc24cf86a3ab8c4

Then, tag these images as latest so we can fool the xos installation not download the latest. 

    $ docker tag 526691952aba xosproject/xos-synchronizer-openstack:latest   <<<<<container ID may be different
    $ docker tag 942dccd182d7 xosproject/xos:latest                           <<<<<container ID may be different
    $ docker tag d23003c947cc xosproject/xos-synchronizer-onboarding:latest  <<<<<container ID may be different
Make again

    $ make
It takes serval minutes. After it's done, try to login xos GUI via browser (10.155.136.40 in my case with "padmin@vicci.org" and "letmein"). Check the user status, it should be green in the front. You can also see the compute nodes under sites>nodes.

###VTN

Generate vtn-external.yaml：

    root@xos:~/xos/xos/configurations/cord-pod$ make vtn-external.yaml
Edit vtn-external.yaml:

    tosca_definitions_version: tosca_simple_yaml_1_0

    imports:
       - custom_types/xos.yaml

    description: autogenerated node tags file for VTN configuration

    topology_template:
      node_templates:

        service#ONOS_CORD:
          type: tosca.nodes.ONOSService
          requirements:
          properties:
              kind: onos
              view_url: /admin/onos/onosservice/$id$/
              no_container: true
              rest_hostname: 10.155.131.126        <<<<<<ONOS Controller IP
              replaces: service_ONOS_CORD

        service#vtn:
          type: tosca.nodes.VTNService
          properties:
              view_url: /admin/vtn/vtnservice/$id$/
              privateGatewayMac: 00:00:00:00:00:01        <<<<<<The same as network-cfg in the ONOS section
              localManagementIp: 172.27.0.1/24            <<<<<<The same as network-cfg in the ONOS section
              ovsdbPort: 6640                             <<<<<<The same as network-cfg in the ONOS section
              sshUser: root                               <<<<<<NOT SURE, maybe its xos user 
              sshKeyFile: /root/node_key                  <<<<<<Note sure, is it related to the ssh user in ONOS cfg file? Generate this file by yourself, and copy id_rsa into this file
              sshPort: 22
              xosEndpoint: http://10.155.136.41           <<<<<<xos ip
              xosUser: padmin@vicci.org                   <<<<<<xos default user
              xosPassword: letmein                        <<<<<<xos default password
              replaces: service_vtn

        server8-PowerEdge-R730:                           <<<<<<<compute node1 hostname
          type: tosca.nodes.Node

        # VTN bridgeId field for node server8-PowerEdge-R730
        server8-PowerEdge-R730_bridgeId_tag:
          type: tosca.nodes.Tag
          properties:
              name: bridgeId
              value: of:0000000000000001                 <<<<<<The same as network-cfg in the ONOS section
          requirements:
              - target:
                  node: server8-PowerEdge-R730
                  relationship: tosca.relationships.TagsObject
              - service:
                  node: service#ONOS_CORD
                  relationship: tosca.relationships.MemberOfService

        # VTN dataPlaneIntf field for node server8-PowerEdge-R730
        server8-PowerEdge-R730_dataPlaneIntf_tag:
          type: tosca.nodes.Tag
          properties:
              name: dataPlaneIntf
              value: eth1                               <<<<<<The same as network-cfg in the ONOS section
          requirements:
              - target:
                  node: server8-PowerEdge-R730
                  relationship: tosca.relationships.TagsObject
              - service:
                  node: service#ONOS_CORD
                  relationship: tosca.relationships.MemberOfService

        # VTN dataPlaneIp field for node server8-PowerEdge-R730
        server8-PowerEdge-R730_dataPlaneIp_tag:
          type: tosca.nodes.Tag
          properties:
              name: dataPlaneIp
              value: 11.0.1.10                          <<<<<<<<<<<<<The same as network-cfg in the ONOS section
          requirements:
              - target:
                  node: server8-PowerEdge-R730
                  relationship: tosca.relationships.TagsObject
              - service:
                  node: service#ONOS_CORD
                  relationship: tosca.relationships.MemberOfService
    
        server9-PowerEdge-R730:
          type: tosca.nodes.Node

        # VTN bridgeId field for node server9-PowerEdge-R730
        server9-PowerEdge-R730_bridgeId_tag:
          type: tosca.nodes.Tag
          properties:
              name: bridgeId
              value: of:0000000000000002              <<<<<<The same as network-cfg in the ONOS section 
         requirements:
              - target:
                  node: server9-PowerEdge-R730
                  relationship: tosca.relationships.TagsObject
              - service:
                  node: service#ONOS_CORD
                  relationship: tosca.relationships.MemberOfService

        # VTN dataPlaneIntf field for node server9-PowerEdge-R730
        server9-PowerEdge-R730_dataPlaneIntf_tag:
          type: tosca.nodes.Tag
          properties:
              name: dataPlaneIntf
              value: eth1                                         <<<<<<The same as network-cfg in the ONOS section
          requirements:
              - target:
                  node: server9-PowerEdge-R730
                  relationship: tosca.relationships.TagsObject
              - service:
                  node: service#ONOS_CORD
                  relationship: tosca.relationships.MemberOfService

        # VTN dataPlaneIp field for node server9-PowerEdge-R730
        server9-PowerEdge-R730_dataPlaneIp_tag:
          type: tosca.nodes.Tag
          properties:
              name: dataPlaneIp
              value: 11.0.2.10/24                             <<<<<<The same as network-cfg in the ONOS section
          requirements:
              - target:
                  node: server9-PowerEdge-R730
                  relationship: tosca.relationships.TagsObject
              - service:
                  node: service#ONOS_CORD
                  relationship: tosca.relationships.MemberOfService

        VTN_ONOS_app:
          type: tosca.nodes.ONOSVTNApp
          requirements:
              - onos_tenant:
                  node: service#ONOS_CORD
                  relationship: tosca.relationships.TenantOfService
               - vtn_service:
                  node: service#vtn
                  relationship: tosca.relationships.UsedByService
          properties:
              install_dependencies: https://github.com/Chunhai/Documentations/blob/master/cord-config-1.0-SNAPSHOT.oar,https://github.com/Chunhai/Documentations/blob/master/vtn-1.0-SNAPSHOT.oar          <<<<<<< Not sure if it's right
              dependencies: org.onosproject.drivers, org.onosproject.drivers.ovsdb, org.onosproject.openflow-base, org.onosproject.ovsdb-base, org.onosproject.dhcp
              autogenerate: vtn-network-cfg
Check the docker containers:

    root@xos:~/xos/xos/configurations/cord-pod$ docker ps
    CONTAINER ID        IMAGE                                    COMMAND                  CREATED           STATUS              PORTS                          NAMES
    17e99b9b9ad7        b9812b5fb56a                             "/bin/sh -c '/usr/bin"   16 hours ago        Up 16 hours         8000/tcp                       kickass_williams
    6de10e67fe0d        xosproject/xos-ui                        "python /opt/xos/mana"   4 days ago          Up 4 days           0.0.0.0:80->80/tcp, 8000/tcp   cordpod_xos_ui_1
    5a8a060cd114        xosproject/xos-synchronizer-vtr          "bash -c 'sleep 120; "   4 days ago          Up 4 days           8000/tcp                       cordpod_xos_synchronizer_vtr_1
    7223ca6df99c        xosproject/xos-synchronizer-vsg          "bash -c 'sleep 120; "   4 days ago          Up 4 days           8000/tcp                       cordpod_xos_synchronizer_vsg_1
    de2db4afa53c        xosproject/xos-synchronizer-fabric       "bash -c 'sleep 120; "   4 days ago          Up 4 days           8000/tcp                       cordpod_xos_synchronizer_fabric_1
    3d545d0d7c41        xosproject/xos-synchronizer-onos         "bash -c 'sleep 120; "   4 days ago          Up 4 days           8000/tcp                       cordpod_xos_synchronizer_onos_1
    01bfa4ba4b5e        xosproject/xos-synchronizer-vtn          "bash -c 'sleep 120; "   4 days ago          Up 4 days           8000/tcp                       cordpod_xos_synchronizer_vtn_1
    bc68d18bfbfc        xosproject/xos-synchronizer-onboarding   "bash -c 'cd /opt/xos"   4 days ago          Up 4 days           8000/tcp                       cordpodbs_xos_synchronizer_onboarding_1
    2a9c395465a8        xosproject/xos-synchronizer-openstack    "bash -c 'sleep 120; "   4 days ago          Up 4 days           8000/tcp                       cordpodbs_xos_synchronizer_openstack_1
    b3218b834afa        xosproject/xos                           "python /opt/xos/mana"   4 days ago          Up 4 days           0.0.0.0:81->81/tcp, 8000/tcp   cordpodbs_xos_bootstrap_ui_1
    ca5bef3ccdd2        xosproject/xos-postgres                  "/usr/lib/postgresql/"   4 days ago          Up 4 days           5432/tcp                       cordpodbs_xos_db_1 

Get into xos-synchronizer-onos:

    $ docker exec -it  CONTAINER_ID bash  
CONTAINER_ID, in this case is 3d545d0d7c41.

Add the following two lines in the etc/hosts:

    10.155.136.38 server8-PowerEdge-R730     <<<<<< compute node1 ip and hostname
    10.155.136.39 server9-PowerEdge-R730     <<<<<<< compute node2 ip and hostname

Exit from container, then, 

    root@xos:~/xos/xos/configurations/cord-pod$ make vtn
Go to http://xos_ip/admin/onos/onosapp/, select VTN_ONOS_app (status should be green), then the Attributes tab, and look for the rest_onos/v1/network/configuration/ attribute. You can change it or replace with your customized cfg file.

In the ONOS terminal:

    $ cordvtn-nodes 
    onos> cordvtn-nodes
    hostname=server8-PowerEdge-R730, hostMgmtIp=10.155.136.38/24, dpIp=11.0.1.10/24, br-int=of:0000000000000001, dpIntf=eth1, init=COMPLETE
    hostname=server9-PowerEdge-R730, hostMgmtIp=10.155.136.39/24, dpIp=11.0.2.10/24, br-int=of:0000000000000002, dpIntf=eth1, init=COMPLETE
    Total 2 nodes
Make sure the init is COMPLETE, if not, try to push the network-cfg.json file in ONOS Settings section manually again.

###ONOS_FABRIC
This section assumes you have already known how to deploy the segment routing with hard switches, if not, please refer to [Deployment of segment routing](https://github.com/Chunhai/Documentations/wiki/Deployment-of-Segment-Routing-with-hard-switches). Besides, the controller IP of ONOS that controls fabric and runs SR, in my case, is 10.155.136.42. Also, modify the location of each server of the fabric.

Generate fabric.yaml:

    root@xos:~/xos/xos/configurations/cord-pod$ make fabric.yaml

Edit the fabric.yaml file, change the rest_hostname to the ONOS controller IP, e.g., 10.155.136.42. Then,

    root@xos:~/xos/xos/configurations/cord-pod$ make fabric

Now, check the following things: 

Firstly, check the OVS status in each compute node, the bridge (br-int by default) IP should be the dataPlaneIp in the ONOS Settings section. If not, manually set them again. Besides, the controller IP of both OVSs should be ONOS (that runs VTN), e.g., 10.155.131.126. If not, manually set them by $ sudo ovs-vsctl set-controller br-int tcp: 10.155.131.126. In addition, the dataPlaneIntf (eth1) should be automatically attached to the bridge and the IP of eth1 should be removed at the same time.  

Secondly, check the cordvtn-nodes again, if the status is not COMPLETE, push the configuration file again.

Thirdly, check:

    $ sudo route add -net 11.0.1.0/24 gw 11.0.2.254 dev br-int    <<<<<<<<<In the server which br-int ip is 11.0.2.10
    $ sudo route add -net 11.0.2.0/24 gw 11.0.1.254 dev br-int     <<<<<<<<In the server which br-int ip is 11.0.1.10

Lastly, run the ONOS (segmentrouting) and push the fabric configuration file (not the same as above). In each compute node, you should be able to ping the other OVS with the current one. For example, ping -I br-int 11.0.1.10 or 11.0.2.10 should work.

### VSG
Modify the cord-vtn-vsg.yaml, comment the vOLT_ONOS_app section (Not ready yet). Besides, change addresses_vsg and  addresses_exampleservice-public section so that it contains the IP address block, gateway IP, and gateway MAC of the CORD fabric. 

    root@xos:~/xos/xos/configurations/cord-pod$ make cord
After this, an instance should be created successfully. Enjoy!