We have done a single-site E-CORD test demo as described in https://github.com/Chunhai/Documentations/wiki/E-CORD-Demo-(ntopng)---Single-Site

Now we can connect the two sites together.

See the architecture diagram below. 

![dual site connection diagram](https://github.com/Chunhai/Documentations/blob/master/Images/two%20sites%20connection.png)

## Network Plumbing

Two things you need to do to connect the two single-sites.

### 1. Modify the ONOS-sr configuration file of one site

In our case, we changed site 2's ONOS-sr configuration file. The only change is at the "apps" section, where we modified the new vlan x-connect ports for the ToR switch that connects to Site 1.

        "apps" : {                        <<<< only changed a little bit in this section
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
                       "ports": [26, 2]    <<<< change the vlan x-connect port 36 to 26, which connects to Site 1
                    }
                ]
            }
        }
    }

### 2. Modify Site 2's Compute Node 1's VLAN IP Address to avoid conflict.

Since we set up the exact same VLAN IP address for the end compute nodes at both sites. We need to change one of them to avoid conflict. In our case, we changed Site 2's left compute node (i.e. server8)'s eth3 IP address to be 100.0.1.50, and its eth3.vlan100 IP address to be 100.0.2.30.



## Test and Demo

Now we should be able to ping from one end compute node at Site 1 to the other end at Site 2.

    server51@OCP-server51:~$ ping -I eth3.100 100.0.2.30

If we keep the ping going, we can test the two VNFs in between, as we did before in the single site demo.

1. ntopng traffice analyzer
2. ebtables firewall

Please refer to https://github.com/Chunhai/Documentations/wiki/E-CORD-Demo-(ntopng)---Single-Site 
for the VNF test.


