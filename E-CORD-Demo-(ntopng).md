 Prerequisites : ONOS (fabric, VTN) are running successfully, ntopng is installed in the target VM .

#TRICK -  Traffic mirrored to ntopng VNF instead of going through it.

This method is actually a trick, the traffic actually doesn't go through the VNF. Generally speaking, ovs copies a duplicated traffic by using mirror port. The original traffic is sent back to fabric with a different VLAN tag (OVS changes the VLAN tag and sends the packet back to the port where it first came in).

## Fabric ONOS

Add VLAN cross-connect in the onos-sr configure file 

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


# Update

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


## Create a new port and a new bridge inside of the VM which installs ntopng VNF

#### Create a new port for the guest VM from OpenStack head/controller node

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

If you check all the nova VMs again, you should see a new port is attached to the VM-1 (i.e. 20.0.1.5)

    server53@OCP-server53:~$ nova list
    +--------------------------------------+------+--------+------------+-------------+---------------------------------------------------------+
    | ID                                   | Name | Status | Task State | Power State | Networks                                                |
    +--------------------------------------+------+--------+------------+-------------+---------------------------------------------------------+
    | 8474e660-a99a-44fe-86d7-22900d311134 | VM-1 | ACTIVE | -          | Running     | net-A-private=20.0.1.3, 20.0.1.5; management=172.27.0.3 |
    | 6dabdf7e-b50b-4d32-8692-9b1002514dd2 | VM-2 | ACTIVE | -          | Running     | net-A-private=20.0.1.4; management=172.27.0.4           |
    | 6235a3d6-8bca-4fba-abe2-08de81992541 | VM-3 | ACTIVE | -          | Running     | management=172.27.0.5; net-B-private=30.0.1.2           |
    +--------------------------------------+------+--------+------------+-------------+---------------------------------------------------------+



First, you'd create a new bridge, e.g., br-test.

    $ sudo brctl addbr br-test

Notice that brctl is not installed in the default image, you should download the package manually (with Internet).

Then, add two interfaces (in my case, eth1 and eth2 are two dataplane interfaces within the same subnet) of the VM to br-test

    $ sudo brctl addif br-test eth1
    $ sudo brctl addif br-test eth2
    $ sudo ip link set br-test up

It should work now!

(? how br-test is connected with ovs? port 20, port 19?)



## ONOS VTN

In the ONOS-vtn GUI, http://10.155.136.57:8181/onos/v1/docs/#!/flows/post_flows_deviceId
Push four rules manually 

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
            "port": "24"
          },
          {
            "type": "VLAN_VID",
            "vlanId": "200"
          }
        ]
      }
    }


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
            "port": "24"
          },
          {
            "type": "VLAN_VID",
            "vlanId": "100"
          }
        ]
      }
    }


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
            "port": "24"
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
            "port": "24"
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



## Notice

1. The source IP and the destination IP should be in the same subnet, otherwise, it does not work.

2. Also, the IP of VLAN interface should be set in a different subnet from the based interface. For example, if you use eth3 to create a interface with tag 100, then eth3.100 and eth3 should be set in different subnet.