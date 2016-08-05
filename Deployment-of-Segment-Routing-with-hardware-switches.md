![Fabric Structure](https://github.com/Chunhai/Documentations/blob/master/Images/Fabric.jpg)
#Install ONOS on your controller machine/VM
If you already have ONOS, please skip this section, otherwise, please refer to [Installing and Running ONOS](https://github.com/Chunhai/Documentations/wiki/Install-and-Run-ONOS-on-OS-X) for details.

#Set IPs on the compute node servers after installing Ubuntu

According to the structure of fabric, manually (system settings->network) set IPs on both servers, eg:

    Port        IPv4                    netmask              gateway                 DNS
    eth0    10.155.136.38            255.255.255.0         10.155.136.38        4.2.2.2 4.2.2.4
    eth1    11.0.1.10                255.255.255.0         11.0.1.254               N/A

Besides, add a route manually in eth1 settings. For example, in the above case, set IP as 11.0.2.0, netmask as 255.255.255.0, and gateway as 11.0.1.254, which means if the server has a packet destined at 11.0.2.x, send to gateway at 11.0.1.254, which is the IP address of the ToR switch.

Similar settings in the other compute node server.

#Set up the switches
In one terminal within the switch: 

    $ ./ofdpa.sh

Then unplug and replug all the cables of all the switches, and make sure all lights turned green. Especially the the cables connect to compute nodes, may need to plug in with strong force to lit the light.

Open another terminal within the switch: 

    $ ./indigo.sh ONOS_sr_IP  <<<<<<<< change the ONOS_sr_IP to the ONOS-sr controller VM IP address

The files mentioned above include all the instructions on the WiKi, see details on [HardSwitchInstallation](https://wiki.onosproject.org/display/ONOS/Hardware+Switch+Installation+Guide)
 
Attention: You need to re-plugin the cables of switches whenever reinstalling the ofdpa package.

#### (Optional:)
To accelerate the process of ssh into all 4 switches and run ofdpa.sh and indigo.sh files, we can create two simple scripts and run them anywhere (e.g. on your personal laptop). Assuming you have allowed the ssh to the switches without key

Just go to where you store the file, and run

    Chengs-MacBook-Pro:~ chengliu$ ./Documents/Huawei/Accton_Switch_Config/accton-fabric-scripts/accton-fabric1-ofdpa-all.sh

What's inside the Script 1: accton-fabric1-ofdpa-all.sh
    #!/bin/bash

    ssh root@10.155.136.11 "./ofdpa.sh" &
    ssh root@10.155.136.12 "./ofdpa.sh" &
    ssh root@10.155.136.13 "./ofdpa.sh" &
    ssh root@10.155.136.14 "./ofdpa.sh" &

After you replug the cables, in another terminal, run:

    Chengs-MacBook-Pro:~ chengliu$ ./Documents/Huawei/Accton_Switch_Config/accton-fabric-scripts/accton-fabric1-indigo-init-all.sh 10.155.136.588     <<<<<< do not forget attach the IP address of ONOS-sr controller

What's inside the Script 2: accton-fabric1-indigo-init-all.sh
    #!/bin/bash

    if [[ -z "$1" ]]; then
        ctrl="10.155.7.195"
    else
        ctrl=$1
    fi

    ssh root@10.155.136.11 "./indigo.sh $ctrl" &
    ssh root@10.155.136.12 "./indigo.sh $ctrl" &
    ssh root@10.155.136.13 "./indigo.sh $ctrl" &
    ssh root@10.155.136.14 "./indigo.sh $ctrl" &



#Run ONOS with the fabric cell and netcfg-cfg.json

Copy netcfg-cfg.json (as below) into the folder of /Applications/config, locally running ONOS will use this cfg by default.

    {
        "ports" : {
        "of:0000000000000017/33" : {   <<<< meaning assign the switch of dpid 17's port 33's IP to be 11.0.2.254
            "interfaces" : [
            {
                "ips" : [ "11.0.2.254/24" ]  <<< be consistent with what you set in compute node IP route
            }
            ]
        },
        "of:0000000000000018/33" : {  <<<< here too
            "interfaces" : [
            {
                "ips" : [ "11.0.1.254/24" ]  <<<< here too
            }
            ]
        }
        },
        "devices" : {
            "of:0000000000000017" : {   <<<< dpid of the leaf switch
                "segmentrouting" : {
                    "name" : "Leaf-R1",
                    "nodeSid" : 101,
                    "routerIp" : "11.0.2.254",
                    "routerMac" : "00:00:00:00:02:80",
                    "isEdgeRouter" : true,
                    "adjacencySids" : []
                }
            },
            "of:0000000000000018" : {       <<<< another leaf
                "segmentrouting" : {
                    "name" : "Leaf-R2",
                    "nodeSid" : 102,
                    "routerIp" : "11.0.1.254",
                    "routerMac" : "00:00:00:00:01:80",
                    "isEdgeRouter" : true,
                    "adjacencySids" : []
                }
            },
            "of:0000000000000019" : {    <<<< spine 
                "segmentrouting" : {
                    "name" : "Spine-R1",
                    "nodeSid" : 103,
                    "routerIp" : "192.168.0.11",
                    "routerMac" : "00:00:01:00:11:80",
                    "isEdgeRouter" : false,
                    "adjacencySids" : []
                }
            },
            "of:0000000000000010" : {   <<<< another spine
                "segmentrouting" : {
                    "name" : "Spine-R2",
                    "nodeSid" : 104,
                    "routerIp" : "192.168.0.22",
                    "routerMac" : "00:00:01:00:22:80",
                    "isEdgeRouter" : false,
                    "adjacencySids" : []
                }
            }
        },
        "hosts" : {
            "00:0e:1e:97:06:22/-1" : {   <<<< change the mac to the compute node's mac associated with the data plane ip
                "basic": {
                    "ips": ["11.0.2.10"],
                    "location": "of:0000000000000017/33"  <<< update this 
                }
            },
            "00:0e:1e:97:04:52/-1" : {   <<< same here
                "basic": {
                    "ips": ["11.0.1.10"],
                    "location": "of:0000000000000018/33"
                }
            }
        }
    }

The cell contains the apps that need to be activated:

    export ONOS_NIC=10.155.131.*
    export OC1="10.155.131.126"             <<<<<<<ONOS IP
    #export OCN="192.168.56.103"

    export ONOS_APPS="drivers,openflow-base,netcfghostprovider,netcfglinksprovider,segmentrouting"

Then, run ONOS:
  
    $ ok clean


ONOS should be running, to check if the config file has been loaded successfully, inside of ONOS-sr running terminal:

    onos> netcfg

You should see the configuration file. Otherwise, you need to push the configure file again. Open a new terminal log into the onos-sr VM, then run the command below. (note: the ip address is the address of the machine which runs the ONOS for segment routing, if it is local (meaning you already log in the onos-sr VM), then use 127.0.0.1)
    
    $ onos-netcfg 127.0.0.1 Applications/config/netcfg-cfg.json

Now you should have successfully installed ONOS-sr and configured the fabric

# Verification

##1. First of all, make sure the correct number of flow rules are installed in ONOS. To view this, log in the ONOS-sr GUI

    http://10.155.136.58:8181/onos/ui/login.html   <<<< change the IP to your ONOS-sr server/VM IP
    user: karaf
    password: karaf

and in the top right corner: "ONOS Summary" section, the number of flows should be 78. If it is less than this, you need to:

    Note: before doing the following, make sure ones-sr is up and running (cell test, ok clean)
    (1) re-run the ./ofdpa.sh
    (2) re-plug all the cables
    (3) re-run the ./indigo.sh ONOS_sr_IP  <<<<<< do not forget the IP address
    (4) refresh the ONOS-sr GUI

If your flow rules are much less (e.g. 16), it is very likely the netcfg-cfg.json was not pushed to ONOS controller. You can check by run netcfg in the terminal where ONOS-sr is actively running. It should display the netcfg-cfg.json file after you run the command. 

    onos> netcfg

If not, push the netcfg-cfg.json file again: (open a new terminal and log into the onos-sr VM)

    $ onos-netcfg 127.0.0.1 Applications/config/netcfg-cfg.json

After all, you may need to repeat the above (1)-(4) steps until you have see 78 flow rules in ONOS-sr GUI.


##2. Ping from one compute node to another through fabric
Now we can verify if one compute node server can ping another compute node server (under a different leaf) going through the fabric. Log in one of the compute node server, then ping the other (force through interface ):

    ping -I eth2 11.0.2.10 <<<<< eth2 is your dataplane interface of your compute node, change the IP to what ever you use

If the ping does not work, check the route table of the server: netstat -nr. Make sure the route to that node is available (remember we manually added a static route when we set up the server IP address, right?)

    server51@OCP-server51:~$ netstat -nr
    Kernel IP routing table
    Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
    0.0.0.0         10.155.136.1    0.0.0.0         UG        0 0          0 eth1
    10.155.136.0    0.0.0.0         255.255.255.0   U         0 0          0 eth1
    11.0.1.0        0.0.0.0         255.255.255.0   U         0 0          0 eth2
    11.0.2.0        11.0.1.254      255.255.255.0   UG        0 0          0 eth2
    192.168.122.0   0.0.0.0         255.255.255.0   U         0 0          0 virbr0
     

# DEBUG

##1. Fabric switches won't show up on ONOS-sr GUI.
Sometimes you may notice running indigo.sh file does not end up with correct output, also ONOS GUI cannot see the fabric.

In this case, you may need to close the ofdpa.sh and indigo.sh terminals, exit ONOS-sr (ctrl+D at ONOS-sr active terminal), and restart onos-sr again.

    cell test
    ok clean

Then repeat the steps to push configuration file, and rerun ofdpa.sh and indigo.sh. If it still does not work, you may need to reinstall ons:

pull onos and install onos again:

    onos-sr@onos-sr-VirtualBox:~$ cd onos
    onos-sr@onos-sr-VirtualBox:~/onos$ git pull

(Note: this pulls the latest ONOS master version. If this does not work, you can try to pull an earlier version by running inside of onos folder: git checkout 264d957a0c770049b630f149870661008042b61a, the long string is the earlier version number, which you can find by: git log)

Then compile the newly pulled onos again:
    
    onos-sr@onos-sr-VirtualBox:~/onos$ mcis

After onos is build again, start onos

    cell test  <<<< assuming you still have the correct test file under onos/tools/test/cell/
    ok clean

Wait a little bit for onos to fully load. Then push the configuration file into onos-sr in a separate terminal

    onos-sr@onos-sr-VirtualBox:~/Applications/config$ onos-netcfg 127.0.0.1 netcfg-cfg.json

(Note: if configuration file cannot be loaded successfully, may need to exit onos and restart again (ok clean)), or try to pull an earlier version of onos (shown above).
    