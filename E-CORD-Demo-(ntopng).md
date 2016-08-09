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

## ONOS VTN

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

## VM that installs ntopng

First, you'd create a new bridge, e.g., br-test.

    $ sudo brctl addbr br-test

Notice that brctl is not installed in the default image, you should download the package manually (with Internet).

Then, add two interfaces (in my case, eth1 and eth2 are two dataplane interfaces within the same subnet) of the VM to br-test

    $ sudo brctl addif br-test eth1
    $ sudo brctl addif br-test eth2
    $ sudo ip link set br-test up

It should work now!

(? how br-test is connected with ovs? port 20, port 19?)


## Notice

1. The source IP and the destination IP should be in the same subnet, otherwise, it does not work.

2. Also, the IP of VLAN interface should be set in a different subnet from the based interface. For example, if you use eth3 to create a interface with tag 100, then eth3.100 and eth3 should be set in different subnet.