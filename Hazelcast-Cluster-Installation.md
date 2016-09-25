## Pre-Required
    - The Hazelcast cluster will have 03 nodes
    - Node01 - IP: 192.168.59.103
    - Node02 - IP: 192.168.59.105
    - Node03 - IP: 192.168.159.106
    - Managemnt - IP: 192.168.59.104

You need to install the following tools on CentOS7
    # sudo yum install unzip

## Step 1: Download Hazelcast 3.7.1
    - URL: https://github.com/iotsol/sw-repos/tree/master/caching
    - Save all files to **/opt/sw/caching** folder
    - Note: the hazelcast-3.7.1.zip file was split into multiple file jhazelcast-3.7.1.zip[aa-ae]

## Step 2: Build hazelcast-3.7.1.zip by executing

    # cd /opt/sw/caching
    # sudo chmod 775 join-hazelcast.sh
    # sudo ./join-hazelcast.sh

## Step 3: Install hazelcast-3.7.1

>     # cd /opt/sw/caching
>     # sudo unzip hazelcast-3.7.1.zip
>     # sudo mv hazelcast-3.7.1/ /opt/

Note: all Management, Node01-03 have the same structure - /opt/hazelcast-3.7.1

## Step 4: Master - Start & Stop Management (192.168.59.104)
- Update permission for all scripts

>     # cd /opt/hazelcast-3.7.1/mancenter/
>     # sudo chmod 775 *.sh

- Start Management Console
>     # sudo ./startManCenter.sh

Note: Management console only supports 02 members (Node) in group 

## Step 5: Node 01 - Configuration, Start & Stop Node01 (192.168.59.103)

- Configuration

    # cd /opt/hazelcast-3.7.1/bin
    # sudo vi hazelcast.xml

>     - update management-center data
>     - update multicast data
>     - update tcp-ip data

           <management-center **enabled="true"**>**http://192.168.59.104:8080/mancenter**</management-center>

            <multicast **enabled="false"**>
                <multicast-group>224.2.2.3</multicast-group>
                <multicast-port>54327</multicast-port>
            </multicast>
            <tcp-ip enabled="true">
                <!-- <interface>127.0.0.1</interface> -->
                <interface>**192.168.59.103**</interface>
                <member-list>
                    <member>**192.168.59.103<**/member>
                    <member>192.168.59.105</member>
                    <member>192.168.59.106</member>
                </member-list>
            </tcp-ip>

## Step 6: Node 02 - Configuration, Start & Stop Node01 (192.168.59.105)

## Step 7: Node 03 - Configuration, Start & Stop Node01 (192.168.59.106)