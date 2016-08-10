 Prerequisites : ONOS (fabric, VTN) are running successfully, ntopng, ebtables, bridge-utils have been installed in the target VM .

#TRICK -  Traffic mirrored to ntopng VNF instead of going through it. (ON.LAB E-CORD Demo at ONS 2016)

This method is actually a trick, the traffic actually doesn't go through the VNF. Generally speaking, ovs copies a duplicated traffic by using mirror port. The original traffic is sent back to fabric with a different VLAN tag (OVS changes the VLAN tag and sends the packet back to the port where it first came in).

## Fabric ONOS

Add VLAN cross-connect apps in the onos-sr configure file 

    {
      "apps" : {
        "org.onosproject.segmentrouting" : {
          "xconnect" : {
            "of:0000000000000018" : [ {    <<<< change to your ToR switch ID
              "vlan" : 100,
              "ports" : [ 33, 34 ],        <<<< change to your x-connect ports for vlan 100
              "name" : "xtest"
            }, 
            {
              "vlan" : 200,
              "ports" : [ 33, 35 ]         <<<< change to your x-connect ports for vlan 200
            } ]
          }
        }
      },
      "hosts" : {
        "00:0E:1E:97:04:52/None" : {
          "basic" : {
            "ips" : [ "11.0.1.10" ],
            "location" : "of:0000000000000018/33"
          }
        },
        "00:0E:1E:97:06:22/None" : {
          "basic" : {
            "ips" : [ "11.0.2.10" ],
            "location" : "of:0000000000000017/33"
          }
        }
      },
      "links" : { },
      "ports" : {
        "of:0000000000000018/33" : {
          "interfaces" : [ {
            "ips" : [ "11.0.1.254/24" ]
          } ]
        },
        "of:0000000000000017/33" : {
          "interfaces" : [ {
            "ips" : [ "11.0.2.254/24" ]
          } ]
        }
      },
      "devices" : {
        "of:0000000000000018" : {
          "segmentrouting" : {
            "name" : "Leaf-R2",
            "nodeSid" : 102,
            "routerIp" : "11.0.1.254",
            "routerMac" : "00:00:00:00:01:80",
            "isEdgeRouter" : true,
            "adjacencySids" : [ ]
          }
        },
        "of:0000000000000017" : {
          "segmentrouting" : {
            "name" : "Leaf-R1",
            "nodeSid" : 101,
            "routerIp" : "11.0.2.254",
            "routerMac" : "00:00:00:00:02:80",
            "isEdgeRouter" : true,
            "adjacencySids" : [ ]
          }
        },
        "of:0000000000000010" : {
          "segmentrouting" : {
            "name" : "Spine-R2",
            "nodeSid" : 104,
            "routerIp" : "192.168.0.22",
            "routerMac" : "00:00:01:00:22:80",
            "isEdgeRouter" : false,
            "adjacencySids" : [ ]
          }
        },
        "of:0000000000000019" : {
          "segmentrouting" : {
            "name" : "Spine-R1",
            "nodeSid" : 103,
            "routerIp" : "192.168.0.11",
            "routerMac" : "00:00:01:00:11:80",
            "isEdgeRouter" : false,
            "adjacencySids" : [ ]
          }
        }
      }
    }

## VTN ONOS

Push two flow rules to ONOS manually. The purpose is to let ovs change the VLAN tag of incoming packets and send it back to the port where the packet came in, for VLAN tag 100 and 200 in both directions. 

### The first one
    {
      "priority": 60000,
      "timeout": 0,
      "isPermanent": true,
      "deviceId": "of:0000000000000001",
      "treatment": {
        "instructions": [
          {
            "type":"L2MODIFICATION",
            "subtype":"VLAN_ID",
            "vlanId":200
          },
          {
            "type": "OUTPUT",
            "port": "IN_PORT"
          }
        ]
      },
      "selector": {
        "criteria": [
          {
            "type": "IN_PORT",
            "port": "9"
          },
          {
            "type": "VLAN_VID",
            "vlanId": "100"
          }
        ]
      }
    }

### The second one 
    {
      "priority": 60000,
      "timeout": 0,
      "isPermanent": true,
      "deviceId": "of:0000000000000001",
      "treatment": {
        "instructions": [
          {
            "type":"L2MODIFICATION",
            "subtype":"VLAN_ID",
            "vlanId":100
          },
          {
            "type": "OUTPUT",
            "port": "IN_PORT"
          }
        ]
      },
      "selector": {
        "criteria": [
          {
             "type": "IN_PORT",
            "port": "9"
          },
          {
            "type": "VLAN_VID",
            "vlanId": "200"
          }
        ]
      }
    }

## Set mirror port on OVS

For example, set tap8eefoo45-b4 (the interface of VM) as the mirror port of eth1 (DataPlane Interface)

    $ sudo ovs-vsctl -- set bridge br-int mirrors=@m -- --id=@eth1 get Port eth1 -- --id=@tap8eef0045-b4 get Port tap8eef0045-b4 -- --id=@m create Mirror name=mirror_test select-dst-port=@eth1 select-src-port=@eth1 output-port=@tap8eef0045-b4

Check if it exists:

    $ sudo ovs-vsctl list Mirror

Clear mirror port settings:

    $ sudo ovs-vsctl clear bridge br-int mirrors


# TRICK FIXED - Traffic now flow through VM/VNF

As mentioned, the above method is actually a trick. Now Let's try a different way that the traffic does go through the VM/VNF. 

## Physical Connection

See the diagram below for an architecture overview.

![VNF flow setup no trick](https://github.com/Chunhai/Documentations/blob/master/Images/VNF%20flow%20setup%20no%20trick.png)

In this example setup, we reused the same compute node (but different ethernet ports) as the traffic generator. On the compute node servers, we manually set up the IP address of the newly connected ethernet port (i.e. eth3) to be 100.0.1.10 (on the "PE" side). Notice that: later on, we will configure the IP address of eth3.vlan100 as 100.0.2.10, but for eth3 port itself, the IP is 100.0.1.10. So do not be confused.

Do the same thing on the "optical 9800" side.

## ONOS Fabric

Modify the onos-sr configuration file to add VLAN Cross-Connect (xconnect) rules under the "apps" section. Need to modify the physical switch id and port numbers according to your setup.

    {
        "ports" : {
        "of:0000000000000017/33" : {
            "interfaces" : [
            {
                 "ips" : [ "11.0.2.254/24" ]
            }
            ]
        },
        "of:0000000000000018/33" : {
            "interfaces" : [
            {
                "ips" : [ "11.0.1.254/24" ]
            }
            ]
        }
        },
        "devices" : {
            "of:0000000000000017" : {
                "segmentrouting" : {
                    "name" : "Leaf-R1",
                    "nodeSid" : 101,
                    "routerIp" : "11.0.2.254",
                    "routerMac" : "00:00:00:00:02:80",
                    "isEdgeRouter" : true,
                    "adjacencySids" : []
                }
            },
            "of:0000000000000018" : {
                "segmentrouting" : {
                    "name" : "Leaf-R2",
                    "nodeSid" : 102,
                    "routerIp" : "11.0.1.254",
                    "routerMac" : "00:00:00:00:01:80",
                    "isEdgeRouter" : true,
                    "adjacencySids" : []
                }
            },
            "of:0000000000000019" : {
                "segmentrouting" : {
                    "name" : "Spine-R1",
                    "nodeSid" : 103,
                    "routerIp" : "192.168.0.11",
                    "routerMac" : "00:00:01:00:11:80",
                    "isEdgeRouter" : false,
                    "adjacencySids" : []
                }
            },
            "of:0000000000000010" : {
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
            "00:0e:1e:97:06:22/-1" : {
                "basic": {
                    "ips": ["11.0.2.10"],
                    "location": "of:0000000000000017/33"
                }
            },
             "00:0e:1e:97:04:52/-1" : {
                "basic": {
                    "ips": ["11.0.1.10"],
                    "location": "of:0000000000000018/33"
                }
            }
        },
        "apps" : {                        <<<< add this "apps" section, change to your switch and port setup
            "org.onosproject.segmentrouting" : {
                "xconnect": {
                    "of:0000000000000018": [
                        {
                            "vlan": 100,
                            "ports": [33, 34],
                            "name": "xtest"
                         },
                       {
                          "vlan": 200,
                          "ports": [33, 18]
                        }
                    ],
                    "of:0000000000000010": [
                        {
                           "vlan": 200,
                           "ports": [18, 2]
                        }
                    ],
                    "of:0000000000000017": [
                        {
                           "vlan": 200,
                           "ports": [36, 2]
                        }
                    ]
                }
            }
        }
    }


## Create a new port and a new bridge for the VM which installs ntopng VNF

### Create a new port for the guest VM from OpenStack head/controller node

From OpenStack Head/Controller node terminal.

    server53@OCP-server53:~$ source devstack/openrc   <<<< authorization

Check current network list and the corresponding network ID

    server53@OCP-server53:~$ nova net-list
    +--------------------------------------+---------------+------+
    | ID                                   | Label         | CIDR |
    +--------------------------------------+---------------+------+
    | 384d2daa-63ba-4900-af28-3814f7f3c92f | management    | None |
    | 3e5e4e7e-bcb3-498f-804c-4149fe9f8d62 | net-A-private | None |
    | 3ecfcf0d-e6c8-4602-8180-e2f5983fe764 | net-B-private | None |
    +--------------------------------------+---------------+------+
    
Create a new port in the tenant network where your VM (ntopng VNF) resides. In this case, it's net-A-private's network ID: 3e5e4e7e-bcb3-498f-804c-4149fe9f8d62.

    server53@OCP-server53:~$ neutron port-create 3e5e4e7e-bcb3-498f-804c-4149fe9f8d62   <<<< change the network ID to whatever in your case

Find out the port ID of the port you just created. In this case, it is IP address 20.0.1.5's corresponding port ID: 13fb5f85-19f8-4c39-8233-1b34f454cfc0

    server53@OCP-server53:~$ neutron port-list

    +--------------------------------------+------+-------------------+------------------------------------------ -----------------------------------------+
    | id                                   | name | mac_address       | fixed_ips                                                                             |
    +--------------------------------------+------+-------------------+-----------------------------------------------------------------------------------+
    | 107d496a-c5e6-409c-aade-cfa4aa739fb4 |      | fa:16:3e:27:60:35 | {"subnet_id": "cdc71d37-8faf-44a6-95ea-dbccb4040333", "ip_address": "172.27.0.4"} |
    | 13fb5f85-19f8-4c39-8233-1b34f454cfc0 |      | fa:16:3e:72:c7:42 | {"subnet_id": "7ece0724-e7c2-45a4-8f90-fb793ba7e8b0", "ip_address": "20.0.1.5"}   |
    | 1eb1b0a9-041e-4530-9099-5b32a4b363b5 |      | fa:16:3e:0e:f7:0b | {"subnet_id": "7ece0724-e7c2-45a4-8f90-fb793ba7e8b0", "ip_address": "20.0.1.4"}   |
    | 444faeab-7f2a-435e-915a-40d595766739 |      | fa:16:3e:7e:35:5e | {"subnet_id": "7ece0724-e7c2-45a4-8f90-fb793ba7e8b0", "ip_address": "20.0.1.2"}   |
    | 54428846-211e-4ebe-bf22-bb18314b681d |      | fa:16:3e:dd:05:0f | {"subnet_id": "8cb9a435-938a-4bfc-bbdd-2cb9eee9634e", "ip_address": "30.0.1.2"}   |
    | 8930c965-7279-4ac6-a961-9345aa093df0 |      | fa:16:3e:5d:64:8b | {"subnet_id": "7ece0724-e7c2-45a4-8f90-fb793ba7e8b0", "ip_address": "20.0.1.3"}   |
    | a3c9d6e0-35bb-4823-ba2a-eaece4515c11 |      | fa:16:3e:4b:d1:6b | {"subnet_id": "cdc71d37-8faf-44a6-95ea-dbccb4040333", "ip_address": "172.27.0.5"} |
    | b47264bd-5881-4026-8ed9-a31e7a20554c |      | fa:16:3e:d8:11:1a | {"subnet_id": "cdc71d37-8faf-44a6-95ea-dbccb4040333", "ip_address": "172.27.0.3"} |
    | b619a77c-5a44-4482-865c-101a5b44a704 |      | fa:16:3e:56:63:ea | {"subnet_id": "cdc71d37-8faf-44a6-95ea-dbccb4040333", "ip_address": "172.27.0.2"} |
    +--------------------------------------+------+-------------------+-----------------------------------------------------------------------------------+

List all your nova VMs and their VM ID. In this case, it is VM-1 where ntopng VNF resides, and its VM ID is 8474e660-a99a-44fe-86d7-22900d311134

    server53@OCP-server53:~$ nova list

    +--------------------------------------+------+--------+------------+-------------+-----------------------------------------------+
    | ID                                   | Name | Status | Task State | Power State | Networks                                      |
    +--------------------------------------+------+--------+------------+-------------+-----------------------------------------------+
     | 8474e660-a99a-44fe-86d7-22900d311134 | VM-1 | ACTIVE | -          | Running     | net-A-private=20.0.1.3; management=172.27.0.3 |
     | 6dabdf7e-b50b-4d32-8692-9b1002514dd2 | VM-2 | ACTIVE | -          | Running     | net-A-private=20.0.1.4; management=172.27.0.4 |
     | 6235a3d6-8bca-4fba-abe2-08de81992541 | VM-3 | ACTIVE | -          | Running     | management=172.27.0.5; net-B-private=30.0.1.2 |
     +--------------------------------------+------+--------+------------+-------------+-----------------------------------------------+

Finally attach the new port we just created to this guest VM where VNF resides. The format of the interface-attach command below is:  nova interface-attach --port-id port_ID VM_ID

    server53@OCP-server53:~$ nova interface-attach --port-id 13fb5f85-19f8-4c39-8233-1b34f454cfc0 8474e660-a99a-44fe-86d7-22900d311134   

If you list all the nova VMs again, you should see a new port has been attached to the VM-1 (i.e. 20.0.1.5)

    server53@OCP-server53:~$ nova list
    +--------------------------------------+------+--------+------------+-------------+---------------------------------------------------------+
    | ID                                   | Name | Status | Task State | Power State | Networks                                                |
    +--------------------------------------+------+--------+------------+-------------+---------------------------------------------------------+
    | 8474e660-a99a-44fe-86d7-22900d311134 | VM-1 | ACTIVE | -          | Running     | net-A-private=20.0.1.3, 20.0.1.5; management=172.27.0.3 |
    | 6dabdf7e-b50b-4d32-8692-9b1002514dd2 | VM-2 | ACTIVE | -          | Running     | net-A-private=20.0.1.4; management=172.27.0.4           |
    | 6235a3d6-8bca-4fba-abe2-08de81992541 | VM-3 | ACTIVE | -          | Running     | management=172.27.0.5; net-B-private=30.0.1.2           |
    +--------------------------------------+------+--------+------------+-------------+---------------------------------------------------------+

### Create a new bridge inside the guest VM 

Now log into the guest VM. You need to login through the compute node first.

First, you'd create a new bridge, e.g., br-test.

    $ sudo brctl addbr br-test

Notice that brctl package is not installed in the default Ubuntu image, you should have downloaded the package manually when the guest VM had Internet access (sudo apt-get install bridge-utils). If not, unfortunately, you have to pause here, and go to https://github.com/Chunhai/Documentations/wiki/How-to-configure-the-VM-so-that-it-can-access-Internet to get Internet access for the VM, install the needed package, then tear down the Internet access, and continue from below.

Run ifconfig to see what are current interfaces. You should have 1 management interface, 2 data plane interfaces within the same subnet (one of which was just created in the previous step), and 1 local loopback interface.

Then, add the two dataplane interfaces (in my case, eth1 and eth2) of the VM to the bridge (br-test) we just created.

    $ sudo brctl addif br-test eth1
    $ sudo brctl addif br-test eth2
    $ sudo ip link set br-test up    <<<< bring the new bridge up

### Create a VLAN interfaces for compute nodes at two ends (to mimic PE and Optical Equipment)

We need to create a VLAN interface on each of the two compute nodes.

Login one of the two compute nodes server. Load the 8021q module into the kernel.

    sudo modprobe 8021q

Create a new interface that is a member of a specific VLAN, VLAN id 100 is used on the left side compute node. We use the physical interface eth3 as the base in this example. This command will add an additional interface next to the physical interfaces which have been configured already, so your existing configuration of eth3 will not be affected.

    sudo vconfig add eth3 100

Assign an address (i.e. 100.0.2.10) to the new VLAN interface 

    sudo ip addr add 100.0.2.10/24 dev eth3.100

#### Notice 1: Since the above command is not permanent. So whenever you re-plug the cable to that interface (you will notice the eth3.100 interface no longer has the assigned IP address), you will need to redo the above command.

Starting the new VLAN interface

    sudo ip link set up eth3.100

#### Notice 2: Repeat the above steps for the other end of compute node, except change the IP address to 100.0.2.20 and VLAN 200 of eth3.


## Check Topology and Port Numbers of OVS

Now we need to find out what are the port numbers of the various interfaces of OVS, so that we can push correct flow rules to OVS for vlan cross-connect in the next step.

#### OVS southbound ports to VM

First find out the OVS port numbers of the two ports that connect to VM. From ONOS-vtn GUI topology view.

    http://10.155.136.57:8181/onos/ui/index.html#/topo

By moving the mouse over the links connect OVS and VM/Ports, you can see the port number of the two links. In my case, it is OVS port 19 and port 20 which are connected to the VM.

#### OVS northbound ports to ToR switch

From ONOS-vtn active running terminal, by running cordvtn-node-check command, you can find out the OVS port number that is connected to ToR switch.

    onos> cordvtn-node-check OCP-server51  <<<< change the hostname to yours which can be found by the cordvtn-nodes command

    Current state : COMPLETE
    br-int created and connected to ONOS : OK (of:0000000000000001)
    VXLAN interface added to br-int : OK
    Data plane interface is added to br-int and enabled : OK (eth2)
    IP flushed from data plane interface : OK (eth2)
    Data plane IP added to br-int : OK (11.0.1.10/24)
    Local management IP added to br-int : OK (172.27.0.1/24)

    [DEBUG]
    of:0000000000000001 available=true driver=ovs {managementAddress=10.155.136.51, protocol=OF_13, channelId=10.155.136.51:41374}
    port=LOCAL state=enabled {portName=br-int, portMac=7c:fe:90:bf:a1:30}
    port=1 state=enabled {portName=vxlan, portMac=fe:88:7b:6f:0e:fe}
    port=19 state=enabled {portName=tap8930c965-72, portMac=fe:16:3e:5d:64:8b}
    port=4 state=enabled {portName=tapb47264bd-58, portMac=fe:16:3e:d8:11:1a}
    port=5 state=enabled {portName=tap54428846-21, portMac=fe:16:3e:dd:05:0f}
    port=6 state=enabled {portName=tapa3c9d6e0-35, portMac=fe:16:3e:4b:d1:6b}
    port=26 state=enabled {portName=eth1, portMac=7c:fe:90:bf:a1:30}
    port=20 state=enabled {portName=tap13fb5f85-19, portMac=fe:16:3e:72:c7:42}

Since eth1 is my dataplane interface that connects the compute node (as well as the OVS) to the ToR switch, so port 26 is the port number of the northbound interface of OVS.

Therefore, my OVS ports and flows are shows as follows:

![OVS ports and flows](https://github.com/Chunhai/Documentations/blob/master/Images/OVS%20ports%20and%20flow.png)

    
## Post Flow Rules to OVS through ONOS-vtn API portal

From the ONOS-vtn API portal, http://10.155.136.57:8181/onos/v1/docs/#!/flows/post_flows_deviceId (change the IP address in the link to your ONOV-vtn running server/VM's IP address)

The portal looks like this:

![ONOS API Portal](https://github.com/Chunhai/Documentations/blob/master/Images/ONOS%20API%20Portal.png)

Post four flow rules individually to the OVS. Click "Try It Out!" to apply. If you see "no content" in the Response Body at the bottom of the portal, it means the flow rule has been successfully posted.

#### Flow Rule No.1

    {
      "priority": 60000,
      "timeout": 0,
      "isPermanent": true,
      "deviceId": "of:0000000000000001",
      "treatment": {
        "instructions": [
          {
            "type": "OUTPUT",
            "port": "20"
          }
        ]
      },
      "selector": {
        "criteria": [
          {
             "type": "IN_PORT",
            "port": "26"
          },
          {
            "type": "VLAN_VID",
            "vlanId": "200"
          }
        ]
      }
    }

#### Flow Rule No.2

    {
      "priority": 60000,
      "timeout": 0,
      "isPermanent": true,
      "deviceId": "of:0000000000000001",
      "treatment": {
        "instructions": [
          {
            "type": "OUTPUT",
            "port": "19"
          }
        ]
      },
      "selector": {
        "criteria": [
          {
            "type": "IN_PORT",
            "port": "26"
          },
          {
            "type": "VLAN_VID",
            "vlanId": "100"
          }
        ]
      }
    }

#### Flow Rule No.3

    {
      "priority": 60000,
      "timeout": 0,
      "isPermanent": true,
      "deviceId": "of:0000000000000001",
      "treatment": {
        "instructions": [
          {
            "type":"L2MODIFICATION",
            "subtype":"VLAN_ID",
            "vlanId":200
          },
          {
            "type": "OUTPUT",
            "port": "26"
          }
        ]
       },
      "selector": {
         "criteria": [
          {
            "type": "IN_PORT",
            "port": "20"
          },
          {
            "type": "VLAN_VID",
            "vlanId": "100"
          }
        ]
      }
    }

#### Flow Rule No.4

    {
      "priority": 60000,
      "timeout": 0,
      "isPermanent": true,
      "deviceId": "of:0000000000000001",
      "treatment": {
        "instructions": [
          {
            "type":"L2MODIFICATION",
            "subtype":"VLAN_ID",
            "vlanId":100
          },
          {
            "type": "OUTPUT",
            "port": "26"
          }
        ]
      },
      "selector": {
        "criteria": [
          {
            "type": "IN_PORT",
            "port": "19"
          },
          {
            "type": "VLAN_VID",
            "vlanId": "200"
          }
        ]
      }
    }

## Test

From one end of compute node server's VLAN interface (i.e. eth3.100), you should be able to ping the VLAN interface of the other end of compute node (i.e. eth3.200).

    server51@OCP-server51:~$ ping -I eth3.100 100.0.2.20

Keep the ping going.

### ntopng VNF test

If you log in the ntopng UI from the compute node where the ntopng VNF is installed.

    server51@OCP-server51:~$ firefox &

    from the firefox web browser 
    http://172.27.0.3:3000/   username: admin     password: admin

From the UI you can see the flow talkers between the two compute nodes.


### firewall VNF test

We can use ebtables firewall as a VNF (running on the same server as ntopng) to block the traffic.

Prerequisite: you have installed ebtables on the guest VM (when the VM had Internet access). Refer to the following link to get VM Internet access and install the ebtables firewall VNF. https://github.com/Chunhai/Documentations/wiki/How-to-configure-the-VM-so-that-it-can-access-Internet

While you kept the pinging between the two end compute nodes going, you can turn on and turn off ebtables firewall within the guest VM as follows:

    ubuntu@vm-1:~$ sudo ebtables -P FORWARD DROP   <<<< simply drops all the traffic

    ubuntu@vm-1:~$ sudo ebtables -P FORWARD ACCEPT   <<<< RESUME

The FORWARD DROP command drops all the traffic, therefore, you can see the on-going ping got stopped. 

You can resume the traffic by FORWARD ACCEPT.

Now you completed a single site demo. We can do a cross-site demo by connecting two sites. 


## Notice

1. Everytime you re-plug the cables connect to the compute nodes, you need to reset the VLAN interface's IP address.

2. Everytime you restart ONOS-vtn, you need to manually push the four OVS flow rules again.

3. The source IP and the destination IP should be in the same subnet, otherwise, it does not work.

4. Also, the IP of VLAN interface should be set in a different subnet from the based interface. For example, if you use eth3 to create a interface with tag 100, then eth3.100 and eth3 should be set in different subnet.