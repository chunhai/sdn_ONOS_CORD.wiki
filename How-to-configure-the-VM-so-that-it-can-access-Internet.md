![Internet](https://github.com/Chunhai/Documentations/blob/master/Images/InternetAccess.png)

First, on the nova compute node, where the guest VM who wants to get Internet access resides, you need to create a bridge named "fabric" (it doesn't have to be fabric). 

    server51@OCP-server51:~$ sudo brctl addbr fabric

Create a veth pair: veth0 and veth1 

    server51@OCP-server51:~$ sudo ip link add veth0 type veth peer name veth1

exit ONOS-vtn, then set veth0 as the "dataPlaneIntf" for the corresponding node in onon-vtn network-cfg.json (Applications/config/network-cfg.json)

    "nodes" : [
                {
                   "hostname" : "OCP-server51",
                   "hostManagementIp" : "10.155.136.51/24",
                   "dataPlaneIp" : "11.0.1.10/24",
                   "dataPlaneIntf" : "veth0",        <<<<<<< here
                   "bridgeId" : "of:0000000000000001"
                },

Since the original dataplane interface (eth1 in this example) was still attached to ovs (as you can see from command sudo ovs-vsctl show). We need to detach the original dataplane interface (i.e. eth1) from ovs:

    $ sudo ovs-vsctl del-port br-int eth1    <<<< change to your original dataplane interface name

Now, add veth1 and the new dataplane interface (i.e. eth1), to the fabric bridge. 

    <<< before doing this, make sure you have exited VTN ONOS
    $ sudo brctl addif fabric veth1
    $ sudo brctl addif fabric eth1         <<<< change to your original dataplane interface name
    $ sudo brctl show                      <<<< show the "fabric" bridge and its interfaces you just created 
      bridge name    bridge id       STP enabled interfaces
       fabric      8000.000000000001   no         eth1
                                                  veth1
Set "fabric" bridge's MAC address to be the virtual gateway MAC address, which is the "privateGatewayMac" in network-cfg.json as default.  

    $ sudo ip link set address 00:00:00:00:00:01 dev fabric

Bring up the "fabric" bridge

    $ sudo ip link set fabric up

Now, add routes of your virtual network IP ranges and NAT rules. 

    $ sudo route add -net 12.0.0.0/24 dev fabric         <<<< This net should be the same as the VMs' tenant network that are going to access Internet.
    $ sudo netstat -rn                                   <<<< check if the new route is added in the IP table 
      Kernel IP routing table
      Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
      0.0.0.0         45.55.0.1       0.0.0.0         UG        0 0          0 eth0
      45.55.0.0       0.0.0.0         255.255.224.0   U         0 0          0 eth0
      12.0.0.0        0.0.0.0         255.255.0.0     U         0 0          0 fabric
  
    $ sudo iptables -A FORWARD -d 12.0.0.0/24 -j ACCEPT      <<<< change to your tenant network IP range. These three commands allow forwarding such packets for both source and destination in the filter table of iptable, also setting NAT rules for such packets to Internet through management interface of host server
    $ sudo iptables -A FORWARD -s 12.0.0.0/24 -j ACCEPT      <<<< change to your tenant network IP range.
    $ sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE    <<<< change eth0 to your management IP interface of the host compute node server which you used to access Internet

You should enable ip_forward, of course, as below. 

    $ sudo sysctl net.ipv4.ip_forward=1

Configuration is done. Make sure all interfaces are activated. 

    $ sudo ip link set br-int up
    $ sudo ip link set veth0 up
    $ sudo ip link set veth1 up
    $ sudo ip link set fabric up

Bring up ONOS-vtn (ok clean, then install two .oar, activate, push configuration file). 

You should now be able to ping internet from guest VM

    ubuntu@vm-1:~$ ping 8.8.8.8
    PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
    64 bytes from 8.8.8.8: icmp_seq=1 ttl=57 time=3.04 ms
    64 bytes from 8.8.8.8: icmp_seq=2 ttl=57 time=2.71 ms

# Install VNFs

Great! Now you have internet access, you can install VNFs that you need from Internet. Please follow https://github.com/Chunhai/Documentations/wiki/Create-a-ntopng-Traffic-Analyzer-VNF for ntopng installation.

Also while you still have Internet access for this guest VM, you may want to install the following two things inside of the guest VM:

    ubuntu@vm-1:~$ sudo apt-get install bridge-utils    <<<< for setting up bridge inside of the VM for later traffic hairpining through VM purpose

    ubuntu@vm-1:~$ sudo apt-get install ebtables      <<<<< for future firewall VNF purpose


Potential problems:

1. It seems that this function has some conflicts with VTN. The hosts in different compute nodes cannot ping each other any more. Therefore, after you install the things you need from Internet, you need to tear down the fabric bridge which we just established, in order to get back to the original state.

2. Only hosts in the same subnet and in the same server(compute node) can ping the Internet. In this case, only hosts with IP addresses range of 12.0.0.0/24 can ping the Internet successfully.

# Undo the above actions

## Delete the bridges and ports

From the compute node server terminal, where "fabric" bridge was added, now delete the "fabric" bridge.

    server51@OCP-server51:~$ sudo ip link set fabric down
    ~$ sudo brctl delbr fabric

Shut down the peer ports and delete them

    $ sudo ip link set veth0 down
    $ sudo ip link set veth1 down
    $ sudo ip link del veth0      <<<< veth1 will be deleted automatically since it is paired with veth0

Delete veth0 from the ovs bridge (br-int)

    $ sudo ovs-vsctl del-port br-int veth0

Add the original dataplane interface (i.e. eth1) back to ovs bridge (br-int)

    $ sudo ovs-vsctl add-port br-int eth1   <<<< change eth1 to your original DP interface of the compute node server

In addition, change "dataPlaneIntf" in network-cfg.json (inside of the onos-vtn VM) from veth0 back to your original dataplane interface (i.e. eth1).

## Delete the iptables rules created above.
List the rules:

    $ sudo iptables -L --line-numbers
    Chain INPUT (policy ACCEPT)
    num  target     prot opt source               destination         
    1    ACCEPT     udp  --  anywhere             anywhere             udp dpt:domain
    2    ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:domain
    3    ACCEPT     udp  --  anywhere             anywhere             udp dpt:bootps
    4    ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:bootps

    Chain FORWARD (policy ACCEPT)`
    num  target     prot opt source               destination         `
    1    ACCEPT     all  --  anywhere             192.168.122.0/24     ctstate RELATED,ESTABLISHED`
    2    ACCEPT     all  --  192.168.122.0/24     anywhere            `
    3    ACCEPT     all  --  anywhere             anywhere            `
    4    REJECT     all  --  anywhere             anywhere             reject-with icmp-port-unreachable`
    5    REJECT     all  --  anywhere             anywhere             reject-with icmp-port-unreachable`
    6    ACCEPT     all  --  anywhere             12.0.0.0/16         `
    7    ACCEPT     all  --  12.0.0.0/16          anywhere     `       

    Chain OUTPUT (policy ACCEPT)
    num  target     prot opt source               destination         
    1    ACCEPT     udp  --  anywhere             anywhere             udp dpt:bootpc

Delete the rules by line numbers, eg, FORWARD 6 and 7

    $ sudo iptables -D FORWARD 7
    $ sudo iptables -D FORWARD 6

## Re-run ONOS-VTN and Test

You need to re-start ONOS-vtn by ok clean, install 2 .oar files, activate, push configuration file. Then check the status make sure both compute nodes' status are up:

    onos> cordvtn-nodes
    hostname=OCP-server51, hostMgmtIp=10.155.136.51/24, dpIp=11.0.1.10/24, br-int=of:0000000000000001, dpIntf=eth2, init=COMPLETE
    hostname=OCP-server52, hostMgmtIp=10.155.136.52/24, dpIp=11.0.2.10/24, br-int=of:0000000000000002, dpIntf=eth2, init=COMPLETE
    Total 2 nodes

You should also be able to ping from one guest VM on one compute node to another guest VM on the other compute node now.

    ubuntu@vm-1:~$ ping -I eth0 20.0.1.4
    PING 20.0.1.4 (20.0.1.4) from 20.0.1.3 eth0: 56(84) bytes of data.
    64 bytes from 20.0.1.4: icmp_seq=1 ttl=64 time=1.76 ms
    64 bytes from 20.0.1.4: icmp_seq=2 ttl=64 time=0.715 ms
    64 bytes from 20.0.1.4: icmp_seq=3 ttl=64 time=0.527 ms

Reference:

https://wiki.onosproject.org/display/ONOS/CORD+VTN
     