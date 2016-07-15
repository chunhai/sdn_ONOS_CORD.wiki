Before doing this, you should have already install and run ONOS on your PC. If not, please refer to my previous blog: [Install and Run ONOS on OS X](https://github.com/Chunhai/Documentations/wiki/Install-and-Run-ONOS-on-OS-X)

This demo is executed on OS X, with 1.6.0 SNAPSHOT.

#1 Create a new project
In any folder that doesn't contain pom.xml,run 

    $ onos-create-app. 
As I said in the previous blog, if the terminal doesn't recognize this command. You need to execute 

    $ source $ONOS_ROOT/tools/dev/bash_profile
The terminal should look like this:
![](https://github.com/Chunhai/Documentations/blob/master/Images/01.png)
Input the parameters as following:
![](https://github.com/Chunhai/Documentations/blob/master/Images/2.png)
Attention:
  1. The groupId is suggested start with org.onosproject, also it should not start with Capitals.(I suggest it should be all low cases just in case)
  2. The version value should be the same as the version you installed. In this case, 1.6.0-SNAPSHOT

#3 What did we just do?
It produces a project with three files.

    pom.xml---Maven project file
    Appcomponent.java----Template file
    AppComponentTest.Java.---Test file

#4 Cut the entire folder of example into onos/apps
    $cp -r example ~/onos/apps/

#5 Change the pom.xml files
##Edit the pom.xml of the created example project
###Uncomment the properties area so that it can generate *.oar file when installing.
![](https://github.com/Chunhai/Documentations/blob/master/Images/4.png)
###Add the parent properties
Just copy from any pom.xml file of other projects.
![](https://github.com/Chunhai/Documentations/blob/master/Images/5.png)
##Edit the pom.xml in onos/apps/
Add the example module in this file.
![](https://github.com/Chunhai/Documentations/blob/master/Images/7.png)

#6 Import the project into IDE (in this case eclipse)
LEAVE SPACE, UPDATE LATER

#7 Build and install the project
Choose either terminal or eclipse
##terminal
     example$ mvn clean install -DskipTest
-DskipTest is used to skip the tests, because in my case one of any tests cannot passed(stilling struggling)
##Eclipse
Right lick the project->Run As->Maven clean and then Maven install. As above, one of tests cannot passed, but you can choose to skip the test by commenting checkstyle-plugin
![](https://github.com/Chunhai/Documentations/blob/master/Images/8.png)

#8 Install the module
##Turn on ONOS
    $onos-karaf
## Install the module
Turn on another terminal, go to the target folder it generated in the last step.

    $onos-app 127.0.0.1 install example-1.6.0-SNAPSHOT.oar
##Activate the module
    $onos-app 127.0.0.1 activate org.onosproject.feng.example
##Check in the onos terminal
    onos>feature:list | grep example

#9 Debug 
##Turn on ONOS with debug mode
     $onos-karaf debug
##Debug in eclipse
Eclipse->debug->debug configuration->Remote Java application->new launch configration
![](https://github.com/Chunhai/Documentations/blob/master/Images/9.png)
Now you can start debug!
For example, set a breakpoint at activate function of the AppComponent.java. Then in the onos terminal,:

    onos>app deactivate org.onosproject.feng.example
    onos>app activate org.onosproject.feng.example
Then, you should see the log the in the debug window.

#Reference
http://maojianwei.github.io/2015/11/24/ONOS-in-Practice-for-Share-one-Project-Set-up-Debug-Hot-Deployment/