 Prerequisites : ONOS (fabric, VTN) are running successfully, ntopng is installed in the target VM .

# Fabric ONOS

Add VLAN in the configure file

    {
      "apps" : {
        "org.onosproject.segmentrouting" : {
          "xconnect" : {
            "of:0000000000000018" : [ {
              "vlan" : 100,
              "ports" : [ 33, 34 ],
              "name" : "xtest"
            }, 
            {
              "vlan" : 200,
              "ports" : [ 33, 35 ]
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

# VTN ONOS

Push two flow rules to ONOS manually
## The first one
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

# The second one 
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

# Set mirror port on OVS

For example, set tap8eefoo45-b4 (the interface of VM) as the mirror port of eth1 (DataPlane Interface)

    $ sudo ovs-vsctl -- set bridge br-int mirrors=@m -- --id=@eth1 get Port eth1 -- --id=@tap8eef0045-b4 get Port tap8eef0045-b4 -- --id=@m create Mirror name=mirror_test select-dst-port=@eth1 select-src-port=@eth1 output-port=@tap8eef0045-b4

Check if it exists:

    $ sudo ovs-vsctl list Mirror

Clear mirror port settings:

    $ sudo ovs-vsctl clear bridge br-int mirrors


 