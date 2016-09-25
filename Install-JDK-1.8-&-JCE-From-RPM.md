## Pre-Required
You need to install the following tools on CentOS7

    # sudo yum install wget zip unzip

## Step 1: Download Jdk 1.8
- URL: https://github.com/iotsol/sw-repos/tree/master/platform/jdk
- Save all files to **/opt/sw/platform/jdk** folder
- Note: the jdk-8u102-linux-x64.rpm file was split into multiple file jdk-8u102-linux-x64.rpm[aa-ai]

## Step 2: build jdk-8u102-linux-x64.rpm by executing

    # cd /opt/sw/platform/jdk/
    # sudo chmod 775 join-jdk-8u102.sh
    # sudo ./join-jdk-8u102.sh

## Step 3: install Jdk 1.8

    # cd /opt/sw/platform/jdk/
    # sudo rpm -ivh jdk-8u102-linux-x64.rpm

Note: the jdk 1.8 will be installed into **/usr/java/jdk1.8.0_102** folder

## Step 6: create JAVA_HOME for all users

    # sudo vi /etc/profile.d/java_home.sh
    
    JAVA_HOME=/usr/java/default/

Note: Using command below to enable JAVA_HOME configuration

    # source /etc/profile.d/java_home.sh

## Step 7: test

    # logout and re-login
    # java -version
    # echo $JAVA_HOME

## Step 8: Install JCE 

    # cd /opt/sw/platform/jdk/
    # sudo wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jce/8/jce_policy-8.zip"
    # sudo unzip jce_policy-8.zip
    # cd UnlimitedJCEPolicyJDK8/
    # sudo cp *.jar  $JAVA_HOME/jre/lib/security