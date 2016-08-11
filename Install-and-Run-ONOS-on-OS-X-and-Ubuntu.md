#0. Update Kernel
   for installation on Ubuntu, update the kernel first. Also, if you plan to install the ONOS inside of a Ubuntu VM on top of a server. Do not forget to install vim, openssl-server, git on the Guest Ubuntu VM.

   for OS X, skip this step

    ~$ sudo apt-get update
    ~$ sudo apt-get -y install vim openssh-server git

#1. Getting ONOS source code
    ~$ git clone http://gerrit.onosproject.org/onos
This clones the ONOS repository to your home directory named onos.

#2. Install Karaf and Maven 
    ~$ cd; mkdir Downloads Applications
    ~$ cd Downloads
    $ wget http://archive.apache.org/dist/karaf/3.0.5/apache-karaf-3.0.5.tar.gz
    $ wget http://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
    $ tar -zxvf apache-karaf-3.0.5.tar.gz -C ../Applications/
    $ tar -zxvf apache-maven-3.3.9-bin.tar.gz -C ../Applications/
By default, macbook air/pro should have folders of Download and Applications already. In this case, the first line of command is not necessary.

Also, if you did not use wget on your Mac before, then you need to do the following:

     $ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
     $brew install wget --with-libressl
The first command is to install brew, then use brew install wget

#3. Install Java 8 JDK 
#### For Mac OS X 
Go to System Preference and choose Java, then install/update as you want.

#### For Ubuntu
    ~$ sudo apt-get install software-properties-common -y
    ~$ sudo add-apt-repository ppa:webupd8team/java -y
    ~$ sudo apt-get update
    ~$ sudo apt-get install oracle-java8-installer oracle-java8-set-default -y
It will ask you to acknowledge the license; do so when prompted.
The second step above may prompt for the installation of python-software-properties. If prompted, do so.


#4. Setting environmental variable （JAVA_HOME && ONOS_ROOT && PATH) 
#### for Mac OS X

     $vim ~/.bash_profile

At the end of the file, add the following: (update the jdk version number below, i.e. jdk1.8.0_65.jdk)

     export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_65.jdk/Contents/Home  
     export PATH=$JAVA_HOME/bin:$PATH
     export PATH=$KARAF_ROOT/bin:$PATH
     export ONOS_ROOT=~/onos
     source $ONOS_ROOT/tools/dev/bash_profile

close the current terminal and open a new one for the changes to be effective.

#### for Ubuntu
For Ubuntu, you may need to install vim first, by using the following command:

     ~$ sudo apt-get install vim     
Once vim is installed, then: 

     $vim ~/.bashrc

At the end of the file, add the following: 

     export JAVA_HOME=/usr/lib/jvm/java-8-oracle  
     export ONOS_ROOT=~/onos
     source $ONOS_ROOT/tools/dev/bash_profile
     export PATH=$KARAF_ROOT/bin:$PATH

close the current terminal and open a new one for the changes to be effective.

#5. Building ONOS
     $cd ~/onos
     # pick one of the two methods below to build ONOS
     $mcis               # faster but without test
     $mvn clean install  # slower but with test built-in
When complete, the output should look like the following:

    [INFO] --- maven-bundle-plugin:2.5.3:install (default-install) @ onos-branding ---
    [INFO] Installing org/onlab/onos/onos-branding/1.1.0-SNAPSHOT/onos-branding-1.1.0-SNAPSHOT.jar
    [INFO] Writing OBR metadata
    [INFO] ------------------------------------------------------------------------
    [INFO] Reactor Summary:
    [INFO]
    [INFO] onos-build-conf ................................... SUCCESS [0.697s]
    [INFO] onos .............................................. SUCCESS [2.549s]
    [INFO] onlab-utils ....................................... SUCCESS [1.521s]
    [INFO] onlab-junit ....................................... SUCCESS [4.707s]
    [INFO] onlab-misc ........................................ SUCCESS [8.002s]
    [INFO] onlab-netty ....................................... SUCCESS [3.119s]
    [INFO] onlab-nio ......................................... SUCCESS [2.048s]
    [INFO] onlab-osgi ........................................ SUCCESS [0.635s]
    [INFO] onlab-rest ........................................ SUCCESS [0.637s]
    [INFO] onlab-thirdparty .................................. SUCCESS [2.212s]
    [INFO] onos-core ......................................... SUCCESS [0.481s]
    [INFO] onos-api .......................................... SUCCESS [6.186s]
    [INFO] onos-core-store ................................... SUCCESS [0.641s]
    [INFO] onos-core-trivial ................................. SUCCESS [3.002s]
    [INFO] onos-core-net ..................................... SUCCESS [5.778s]
    [INFO] onos-core-serializers ............................. SUCCESS [2.788s]
    [INFO] onos-core-dist .................................... SUCCESS [8.149s]
    [INFO] onos-json ......................................... SUCCESS [0.615s]
    [INFO] onos-web .......................................... SUCCESS [0.533s]
    [INFO] onos-gui .......................................... SUCCESS [0.888s]
    [INFO] onos-rest ......................................... SUCCESS [1.886s]
    [INFO] onos-cli .......................................... SUCCESS [1.163s]
    [INFO] onos-of ........................................... SUCCESS [0.457s]
    [INFO] onos-of-api ....................................... SUCCESS [8.798s]
    [INFO] onos-providers .................................... SUCCESS [0.431s]
    [INFO] onos-of-providers ................................. SUCCESS [0.473s]
    [INFO] onos-of-provider-device ........................... SUCCESS [1.940s]
    [INFO] onos-of-provider-link ............................. SUCCESS [2.042s]
    [INFO] onos-of-provider-host ............................. SUCCESS [1.562s]
    [INFO] onos-of-provider-packet ........................... SUCCESS [1.946s]
    [INFO] onos-of-provider-flow ............................. SUCCESS [0.821s]
    [INFO] onos-lldp-provider ................................ SUCCESS [1.824s]
    [INFO] onos-host-provider ................................ SUCCESS [1.672s]
    [INFO] onos-of-ctl ....................................... SUCCESS [2.213s]
    [INFO] onos-of-drivers ................................... SUCCESS [0.560s]
    [INFO] onos-apps ......................................... SUCCESS [0.436s]
    [INFO] onos-app-tvue ..................................... SUCCESS [0.625s]
    [INFO] onos-app-fwd ...................................... SUCCESS [0.618s]
    [INFO] onos-app-ifwd ..................................... SUCCESS [0.592s]
    [INFO] onos-app-foo ...................................... SUCCESS [0.814s]
    [INFO] onos-app-mobility ................................. SUCCESS [0.611s]
    [INFO] onos-app-proxyarp ................................. SUCCESS [0.579s]
    [INFO] onos-app-config ................................... SUCCESS [0.626s]
    [INFO] onos-app-sdnip .................................... SUCCESS [5.847s]
    [INFO] onos-app-calendar ................................. SUCCESS [0.631s]
    [INFO] onos-app-optical .................................. SUCCESS [0.732s]
    [INFO] onos-app-metrics .................................. SUCCESS [0.435s]
    [INFO] onos-app-metrics-intent ........................... SUCCESS [0.639s]
    [INFO] onos-app-metrics-topology ......................... SUCCESS [0.681s]
    [INFO] onos-app-oecfg .................................... SUCCESS [1.282s]
    [INFO] onos-features ..................................... SUCCESS [0.442s]
    [INFO] onos-branding ..................................... SUCCESS [0.486s]
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time: 1:40.113s
    [INFO] Finished at: Sat Nov 08 13:49:43 PST 2014
    [INFO] Final Memory: 120M/1453M
    [INFO] ------------------------------------------------------------------------

#6. Running ONOS locally
### Selecting ONOS apps to activate
    $ export ONOS_APPS=drivers,openflow,proxyarp,mobility,fwd
This will configure ONOS with a set of applications that should be automatically activated on startup.
### (Optional) Use a file to save all the commands to be ran for apps activation
If we will run ONOS controller in a cluster in the future, then we may want to create a "test" file under the folder of

    onos/tools/test/cells

which the file include the following command:

    export ONOS_NIC=192.168.52.*  <<<<<< mask of the ip below
    export OC1="192.168.56.101"  <<<<<<< your ONOS-vtn or -sr VM IP
    export OC2="192.168.56.102"
    export OC3="192.168.56.103"

    <<<< if you are running ONOS-vtn, use this one:
    export ONOS_APPS="drivers,drivers.ovsdb,openflow-base,lldpprovider"
    <<<< if you are running ONOS-sr, use this one:
    export ONOS_APPS="drivers,openflow-base,netcfghostprovider,netcfglinksprovider,segmentrouting"

OC1-3 are three servers that all installed ONOS as a cluster, if you only have one server with ONOS, then delete OC2 and OC3, also change the ONOS_NIC address as the mask of OC1's IP address. Then run the following to run all the above commands in the file of "test"

    ~/onos/tools/test/cells$ cell test 


### Running ONOS
    $ ok clean
    Creating local cluster configs for IP 10.1.9.247...
    Setting up hazelcast.xml for subnet 10.1.9.*...
    Staging builtin apps...
    Customizing apps to be auto-activated: drivers,openflow,proxyarp,mobility,fwd...
    Welcome to Open Network Operating System (ONOS)!
         ____  _  ______  ____
        / __ \/ |/ / __ \/ __/
       / /_/ /    / /_/ /\ \
       \____/_/|_/\____/___/
 
    Hit '<tab>' for a list of available commands
    and '[cmd] --help' for help on a specific command.
    Hit '<ctrl-d>' or type 'system:shutdown' or 'logout' to shutdown ONOS.
    onos>
Congratulations! You successfully run ONOS locally!!

Now you can use the following command within ONOS to show all the apps that are currently running actively

    onos> apps -a -s


#7. Log into ONOS GUI
From any web browser, type XXX.XXX.XXX.XXX:8181/onos/ui will lead you in the the ONOS GUI login page. XXX.XXX.XXX.XXX is the IP address of the machine where the ONOS controller is installed. If it is installed locally, you can use the local loopback address of 127.0.0.1

Once the webpage is opened, you use following credentials to log in

    username: karaf

    password: karaf


## Notice: (as of 08/11/2016, may not need this in the future when ON.LAB updates VTN with ONOS v1.7)
For the ONOS that will be used for VTN, we cannot use the latest version v1.7 because VTN is not fully supported in the 1.7 ONOS version. Therefore, we need to pull an earlier version of ONOS for the VTN. 

To do that, we first log into the ONOS-vtn server, under the onos folder where we have installed the latest version of onos.

    onos-vtn@onos-vtn-VirtualBox:~$ cd onos
    onos-vtn@onos-vtn-VirtualBox:~/onos$ git checkout onos-1.6  <<<< pull onos version 1.6

Then build this version locally as shown in Step #5 (mcis or mvn). And then follow from there.

#Reference:
   https://wiki.onosproject.org/display/ONOS/Installing+and+Running+ONOS