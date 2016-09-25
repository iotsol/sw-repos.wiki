## Pre-Required
You need to install the following tools on CentOS7

    # sudo yum install wget zip unzip

## Step 1: Download Maven 3.3.9

    - URL: https://github.com/iotsol/sw-repos/tree/master/platform/maven
    - Save all files to **/opt/sw/platform/maven** folder

## Step 2: Extract and Copy Maven to /opt folder

    # cd /opt/sw/platform/maven
    # sudo tar xzvf apache-maven-3.3.9-bin.tar.gz
    # sudo mv apache-maven-3.3.9 /opt/
   
## Step 3: Create M2_HOME for all user

    # sudo vi /etc/profile.d/maven_home.sh

     export M2_HOME=/opt/apache-maven-3.3.9/ 
     export PATH=$PATH:$M2_HOME/bin

Note: Using command below to enable M2_HOME configuration

    # source /etc/profile.d/maven_home.sh
   
## Test

    # mvn --version
    
    Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T11:41:47-05:00)
    Maven home: /opt/apache-maven-3.3.9
    Java version: 1.8.0_102, vendor: Oracle Corporation
    Java home: /usr/java/jdk1.8.0_102/jre
    Default locale: en_US, platform encoding: UTF-8
    OS name: "linux", version: "3.10.0-327.36.1.el7.x86_64", arch: "amd64", family: "unix"