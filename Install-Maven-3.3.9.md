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
   