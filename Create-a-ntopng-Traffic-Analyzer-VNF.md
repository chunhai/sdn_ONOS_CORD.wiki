The purpose of this page is to show you how to install the Open Source ntopng traffic analyzer VNF on a Ubuntu machine (either server version or desktop version). After then, we show how to create pre-packaged VM image that includes this ntopng VNF, and then port it to OpenStack VM library.


#1. Install ntopng VNF on a Ubuntu VM
   Assuming you have Ubuntu 14.04 LTS operating system, otherwise, change the version number in the command below accordingly.

    ~$ wget http://apt-stable.ntop.org/14.04/all/apt-ntop-stable.deb
    ~$ sudo dpkg -i apt-ntop-stable.deb

then run

    ~$ sudo apt-get clean all
    ~$ sudo apt-get update
    ~$ sudo apt-get install pfring nprobe ntopng ntopng-data n2disk cento nbox

start ntopng

    ~$ sudo service ntopng start

now go to any web browser and type 

    http://<Ubuntu Guest VM's IP address>:3000/
    username: admin
    password: admin

## Notice: Guest VM inside of Compute Node Case

Since guest VM (Ubuntu server version) does not have user interface

Then you can see the GUI of ntopng

#### Notice
if in your GUI, you cannot see the interface you would like to monitor, then you can go to ntopng configuration file to manually add the interface you want to monitor. For example, we modify the configuration file at /etc/ntopng/ntopng.conf to add eth0 and eth1.

    ­-G=/var/tmp/ntopng.pid ­
    -i=eth0, eth1

if you want to stop ntopng service

    ~$ sudo service ntopng stop


    
#2. Package and Port the VM image to OpenStack VM Library


# References
http://packages.ntop.org/apt-stable/