# Install Opendaylight Controller
- Prerequisites:
 1. Linux-base system (recommend: ubuntu 20.04)
 2. Install maven
```
$ apt-cache policy maven
$ sudo apt install maven
$ mvn -v

# turn to your root 

$ cd ~ && mkdir .m2
$ wget -q -O https://raw.githubusercontent.com/opendaylight/odlparent/stable/boron/settings.xml > ~/.m2/settings.xml
```

 3. install jdk and set java environment
```
$ sudo apt-get install openjdk-8-jdk
$ sudo gedit /etc/environment

# add this in bottom

JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"
```
reboot your system

- Download ODL and unzip it [Download](https://nexus.opendaylight.org/content/repositories/public/org/opendaylight/integration/distribution-karaf/0.6.4-Carbon/distribution-karaf-0.6.4-Carbon.zip )


- Start Controller
``$ cd distribution-karaf-0.6.4-Carbon/bin && ./karaf`` 

- Install follow feature in order
```
feature:install odl-restconf 
feature:install odl-l2switch-switch-ui
feature:install odl-openflowplugin-flow-services-ui
feature:install odl-mdsal-apidocs
feature:install odl-dluxapps-applications
```

# Open Controller

**localhost is the IP address of your controller host**
- Open ODL - DLUX in your browser  
  Url: http://localhost:8181/index.html#/yangman/index  
  username: admin  
  password: admin  

- Open ODL RESTful API documentation in your borwser  
  Url: http://localhost:8181/apidoc/explorer/index.html  
  username: admin  
  password: admin   

# Create mininet
- Install mininet `sudo apt-get install mininet`
- Install xterm `sudo apt-get install xterm`

**if you don't need to know Openflow, please directly jump to section <Limit bandwidth/Throughout>**
- Use `sudo mn -c` clean alt network each time 
- Also use postman with DELETE: ``http://<localhost>:8181/restconf/config/opendaylight-inventory:nodes/node/openflow:1/``
- Use `-x` open separate terminals for each host/switch/controller in mininet
- Check flow table in switch: `ovs-ofctl dump-flows s1 -O openflow13`
- Check meter in switch: `ovs-ofctl dump-meters s1 -O openflow13`
- Check flowtable port in switch: `ovs-ofctl show s1 -O openflow13`
- Use this add meter: `ovs-ofctl add-meter s1 meter=1,kbps,band=type=drop,rate=5000 -O OpenFlow13`
- Use this add flow(meter limited data from port 1 and send to port2):`ovs-ofctl add-flow s1 in_port=1,action=meter:1,output:2 -O openflow13`
Then use `ovs-ofctl dump-flows s1 -O openflow13` check again



# Limit bandwidth/Throughout 
Pretend you have already opened ODL, Postman and mininet

```
$ sudo mn --topo single,2 --mac --controller=remote,ip=192.168.56.106,port=6633 --switch ovsk,protocols=OpenFlow13 -x
$ pingall # to test if successfully connected
```

- Submit first HTTP PUT request using Postman to the ODL controller:  
**Use URL**: http://192.168.56.106:8181/restconf/config/opendaylight-inventory:nodes/node/openflow:1/flow-node-inventory:meter/1  
    `192.168.56.106` is ip address of ODL-Controller  
**Method**: PUT  
**Content Type**: application/xml  
**Authorization**: Basic Auth (username/password : admin/admin)  

```
<meter xmlns="urn:opendaylight:flow:inventory">
    <meter-id>1</meter-id>
    <flags>meter-kbps meter-burst</flags>
    <container-name>abcd</container-name>
    <meter-band-headers>
        <meter-band-header>
            <band-id>0</band-id>
            <meter-band-types>
                <flags>ofpmbt-drop</flags>
            </meter-band-types>
            <drop-rate>5000</drop-rate>
            <drop-burst-size>100</drop-burst-size>
            </meter-band-header>
    </meter-band-headers>
    <meter-name>M</meter-name>
</meter>
```
We limit the bandwidth under 5000 kbits/sec by meter1

- Then we set another meter2 with bandwidth under 6000 kbits/sec by same way  
**Use URL**: http://192.168.56.106:8181/restconf/config/opendaylight-inventory:nodes/node/openflow:1/flow-node-inventory:meter/2  
**Method**: PUT  
**Content Type**: application/xml  
**Authorization**: Basic Auth (username/password : admin/admin)  

```
<meter xmlns="urn:opendaylight:flow:inventory">
    <meter-id>2</meter-id>
    <flags>meter-kbps meter-burst</flags>
    <container-name>abcd</container-name>
    <meter-band-headers>
        <meter-band-header>
            <band-id>0</band-id>
            <meter-band-types>
                <flags>ofpmbt-drop</flags>
            </meter-band-types>
            <drop-rate>6000</drop-rate>
            <drop-burst-size>100</drop-burst-size>
            </meter-band-header>
    </meter-band-headers>
    <meter-name>M</meter-name>
</meter>
```

- Now we can test firstly the bandwidth without limitation:

  - Firstly choose h2 as server:  
  `iperf -s -p 12000 -u -P -i 1 -f k`  
  this means h2 is server, set port = 12000, use UDP, always accept connection, interval = 1, format is kbits/sec  

  - Then choose h1 as client:  
  `iperf -c 10.0.0.2 -P 1 -i 1 -p 12000 -f k -t 10 -u -b 7500k`  
  this means h1 is client, connect ip =10.0.0.2, connection number = 1, interval = 1, port = 12000, format is kbits/sec, time = 10s, use UDP, bandwidth = 7500 kbits/sec

    then you can see like this:![Bandwidth_no_limitation.png](https://s2.loli.net/2022/03/12/TCUQYLyFXzM29l8.png)  

- Then we add first flow1 and reduce the bandwidth of flow:  
**Use URL**: http://<localhost>:8181/restconf/config/opendaylight-inventory:nodes/node/openflow:1/table/0/flow/1   
**Method**: PUT  
**Content Type**: application/xml  
**Authorization**: Basic Auth (username/password : admin/admin)  

```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<flow xmlns="urn:opendaylight:flow:inventory">
    <priority>99</priority>
    <flow-name>F1</flow-name>
    <match>
        <ethernet-match>
            <ethernet-type>
                <type>2048</type>
            </ethernet-type>
        </ethernet-match>
        <in-port>1</in-port>
    </match>
    <id>1</id>
    <table_id>0</table_id>
    <instructions>
        <instruction>
            <order>0</order>
            <apply-actions>
                <action>
                   <order>0</order>
                   <output-action>
                <output-node-connector>2</output-node-connector>
                   </output-action>
                </action>
            </apply-actions>
        </instruction>
        <instruction>
            <order>1</order>
            <meter>
                <meter-id>1</meter-id>
            </meter>
        </instruction>
    </instructions>
</flow>
```
You can see the bandwidth be limited to around 5000kbits/sec: ![Bandwidth_lower.png](https://s2.loli.net/2022/03/12/tCES8zYO7TmB6h9.png)

- Lastly we add second flow and upper the bandwith to 6000kbits/sec:  
**Use URL**: http://<localhost>:8181/restconf/config/opendaylight-inventory:nodes/node/openflow:1/table/0/flow/2  
**Method**: PUT  
**Content Type**: application/xml  
**Authorization**: Basic Auth (username/password : admin/admin)  

```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<flow xmlns="urn:opendaylight:flow:inventory">
    <priority>99</priority>
    <flow-name>F2</flow-name>
    <match>
        <ethernet-match>
            <ethernet-type>
                <type>2048</type>
            </ethernet-type>
        </ethernet-match>
        <in-port>1</in-port>
    </match>
    <id>2</id>
    <table_id>0</table_id>
    <instructions>
        <instruction>
            <order>0</order>
            <apply-actions>
                <action>
                   <order>0</order>
                   <output-action>
                <output-node-connector>2</output-node-connector>
                   </output-action>
                </action>
            </apply-actions>
        </instruction>
        <instruction>
            <order>1</order>
            <meter>
                <meter-id>2</meter-id>
            </meter>
        </instruction>
    </instructions>
</flow>
```
You can see the bandwidth be uppered to 6000 kbits/sec: ![Bandwidth_upper.png](https://s2.loli.net/2022/03/12/mDXRbNjEhAOKa2l.png)

