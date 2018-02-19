### In Ubuntu<br>
Check ubuntu version - https://www.howtogeek.com/198615/how-to-check-if-your-linux-system-is-32-bit-or-64-bit/

Verify if it is 64bit, then continue installing Java.

### If setting multiple nodes:<br>
Make sure to have different ip addresses <br>
https://github.com/ravikanth-meka/Important-Notes/wiki/Ubuntu---Basics

### Install Java 

Follow the steps below <br>
https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04#installing-the-oracle-jdk

First, update the package index. <br>
_sudo apt-get update_


Next, install Java. Specifically, this command will install the Java Runtime Environment (JRE). <br>
_sudo apt-get install default-jre_

Installing the Oracle JDK <br>
If you want to install the Oracle JDK, which is the official version distributed by Oracle, you will need to follow a few more steps.<br>

First, add Oracle's PPA, then update your package repository.

_sudo add-apt-repository ppa:webupd8team/java_  
_sudo apt-get update_


### Oracle JDK 8 <br>
This is the latest stable version of Java at time of writing, and the recommended version to install. You can do so using the following command:  <br>

_sudo apt-get install oracle-java8-installer_

### Oracle JDK 9 <br>
This is a developer preview and the general release is scheduled for March 2017. It's not recommended that you use this version because there may still be security issues and bugs. There is more information about Java 9 on the official JDK 9 website. <br>

To install JDK 9, use the following command: <br>

_sudo apt-get install oracle-java9-installer_ <br>

### Install Hadoop