# Process of add a module  
1. add yang in api, use `mvn clean install -DskipTests` to compile  
2. add necessary dependency in `impl/pom.xml`
3. add service in `impl-blueprint.xml`
  - firstly add interface of service:
  `<odl:rpc-service id="salFlowService" interface="org.opendaylight.yang.gen.v1.urn.opendaylight.flow.service.rev130819.SalFlowService"/>`
  - secondly register class:
  `<odl:rpc-implementation ref="controllerImpl"/>`
  - thirdly add bean:
  `<bean id="ControllerImpl" class="org.opendaylight.zsm.impl.ControllerImpl"/>`
4. finish impl-files
5. change `feature/pom.xml`,add dependency
6. change `feature.xml` if necessary



***
# 检查 flow in mininet

`sh ovs-ofctl dump-flows s1 -O Openflow10`



***

# Start Up to build your Modul

```
mvn archetype:generate -DarchetypeGroupId=org.opendaylight.controller -DarchetypeArtifactId=opendaylight-startup-archetype -DarchetypeRepository=https://nexus.opendaylight.org/content/repositories/opendaylight.release/ -DarchetypeCatalog=remote -DarchetypeVersion=1.3.4-Carbon
```

[Working guidance(official guidance is catastrophic!)](https://www.telematika.org/post/developing-odl-apps-getting-started/)  

[Powerpoint vision](https://telematika.org/remark/odl/#27)  

[Offical guidance about toaster(Understanding how functions are written](https://wiki-archive.opendaylight.org/view/OpenDaylight_Controller:MD-SAL:Toaster_Step-By-Step)  

This is a example for project.

```
Define value for property 'copyright': aot.zsm
Define value for property 'groupId': org.opendaylight.zsm
Define value for property 'artifactId': controller ## depend on your module(lower case）
[INFO] Using property: version = 0.1.0-SNAPSHOT
Define value for property 'package' org.opendaylight.zsm: : 
Define value for property 'classPrefix' Controller: : 
```


to implement code in IDE for example IDEA, we can use ssh to connect remote host


***

# Integrate modules onto ODL (only for final demostration)

- add this sentences into this file on your distribution:

`distribution-karaf-0.6.4-Carbon/etc/org.ops4j.pax.url.mvn.cfg`

```
org.ops4j.pax.url.mvn.defaultRepositories= 
file:${karaf.home}/${karaf.default.repository}@id=system.repository@snapshots, 
file:${karaf.data}/kar@id=kar.repository@multi@snapshots
```

- open your modul, in `controller/features/target`(hallo is name of modul) copy the `.kar` file e.g. `controller-features-0.1.0-SNAPSHOT.kar`, paste to `distribution-karaf-0.6.4-Carbon/deploy`

- now you can see the modul if you open DLUX and check it out in Yang UI/Yangman


***

# Implementation and Explanation


## tree and files

this is basic framework of an application

```
├── api
│   ├── pom.xml
│   └── src
│       └── main
│           └── yang
│               └── controller.yang
├── artifacts
│   └── pom.xml
├── cli
│   ├── pom.xml
│   └── src
│       └── main
│           ├── java
│           │   └── org
│           │       └── opendaylight
│           │           └── zsm
│           │               └── cli
│           │                   ├── api
│           │                   │   └── ControllerCliCommands.java
│           │                   ├── commands
│           │                   │   └── ControllerCliTestCommand.java
│           │                   └── impl
│           │                       └── ControllerCliCommandsImpl.java
│           └── resources
│               └── org
│                   └── opendaylight
│                       └── blueprint
│                           └── cli-blueprint.xml
├── deploy-site.xml
├── features
│   ├── pom.xml
│   └── src
│       └── main
│           └── features
│               └── features.xml
├── impl
│   ├── pom.xml
│   └── src
│       ├── main
│       │   ├── java
│       │   │   └── org
│       │   │       └── opendaylight
│       │   │           └── zsm
│       │   │               └── impl
│       │   │                   └── ControllerProvider.java
│       │   └── resources
│       │       └── org
│       │           └── opendaylight
│       │               └── blueprint
│       │                   └── impl-blueprint.xml
│       └── test
│           └── java
├── it
│   ├── pom.xml
│   └── src
│       └── test
│           └── java
│               └── org
│                   └── opendaylight
│                       └── zsm
│                           └── it
│                               └── ControllerIT.java
├── karaf
│   └── pom.xml
├── pom.xml
└── src
    ├── main
    │   └── resources
    │       └── stylesheet.css
    └── site
        └── site.xml

51 directories, 20 files
```

## files  
normally, our steps always like this:  
YANG - blueprint - impl - rest

### controller/api/src/main/yang/controller.yang  
Please use `cd api && mvn clean install -DskipTests` to update the java classes which come from YANG-Tools. 

basic file:
```
module controller {

    yang-version 1;

    namespace "urn:opendaylight:params:xml:ns:yang:controller";

    prefix "controller";



    revision "2015-01-05" {

        description "Initial revision of controller model";

    }

}
```
- module  
Distinguish the YANG files of different modules  

- namespace & prefix  
Each module has a separate namespace to avoid naming conflicts, as well as an abbreviation prefix  

- import  
By importing an external module, you can use the data structure or data type defined in the imported module in this module. The import will give the external module a prefix, and the reference to the content of the imported module will start with prefix  
*if you import something, you must add dependancy in `prm.xml` of api directory.
A example:
```
        <groupId>org.opendaylight.mdsal.model</groupId>
 
        <artifactId>ietf-inet-types-2013-07-15</artifactId>
 
        <version>1.2.2-Carbon</version>
```

- description  
Describes the function of the YANG file or the function of each node  

- revision  
Version Information  

- rpc  
Remote procedure call. It may contain input and output subnodes, which are the input and output data structures required by this rpc, respectively  

- grouping  
A temporary trunk for leaf node 

- leaf  
A kind of data node, used to define attribute values

- type  
Specify the data type of the leaf: uint8, uint16, string, bits, binary, boolean...

more about YANG see [RFC7950](https://datatracker.ietf.org/doc/html/rfc7950), [Chinese vision](https://tonydeng.github.io/rfc7950-zh/)


### controller/impl/src/main/resources/org/opendaylight/blueprint/impl-blueprint.xml  
functionality of blueprint:  
rgistration of the service, and linkage to the Provider. Subsequent to referencing the service and injecting it to the Provider

- Instantiate and register RPC implementation 首先要实例化并注册RPC

```
  <bean id="devicemanagementImpl"
    class="com.ctg.netcontrol.impl.DevicemanagementImpl">
    <argument ref="commanders" />
    <argument ref="mountPointService" />
    <argument ref="dataBroker" />
  </bean>

 <odl:rpc-implementation ref="devicemanagementImpl" />
```

- Get the rpc services of other modules  包括调用自身的RPC

```
<odl:rpc-serviceid="salFlowService"interface="org.opendaylight.yang.gen.v1.urn.opendaylight.flow.service.rev130819.SalFlowService"/>
```

- if we use services from another modul, muss in `prm.xml` of impl folder add dependancy
```

```


### controller/impl/src/main/java/org/opendaylight/zsm/impl/ControllerProvider.java  
The entrance to the project, linked with the blueprint. Functions and data to be added later for initialization

### controller/impl/src/main/java/org/opendaylight/zsm/impl/ControllerImpl.java  
self implement the service.
***
# Start up to try our features

(20.01.2022) Update: Adding and accessing sliced data  

- Prerequisites:
 1. linux-base system (recommend: ubuntu 20.04)
 2. install maven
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


- Compile in the project file  

`$ cd controller && mvn clean install -DskipTests`  
![compile.png](https://s2.loli.net/2022/01/21/ebwa7hy2cdX1KoD.png)

- run karaf  
`karaf/target/assembly/bin/karaf`  
![karaf.png](https://s2.loli.net/2022/01/21/zoqITrjxYPfWtAK.png)


- open ODL - DLUX in your browser  
Url: http://localhost:8181/index.html#/yangman/index  
username: admin  
password: admin  

- find service in modul  

name: controller rev.2015-01-05

there are three choices:
  1. operational: filled with the configuration information that users push through REST API.
  2. config: operational information that comes from the system.
  3. operations: yang-defined RPCs

![operations.png](https://s2.loli.net/2022/01/21/dO5qV81LYrPh6s9.png)
then choose operations and try REST API.

(21.01.2022) Update requirement:

we should implement three module and their features:

- controller: manage slice-info(attribute)
  1. datastore: store slice-info  
  1. RPC: add & get slice-info  
  2. notification: publish slice-info if changed(add, update, delete)  

- vlan: configurate devices and create vlan  
  1. listener: listen slice's change, then configurate devices and create vlan
  2. notification: publish vlan-info if changed(add, update, delete)

- monitor: monitor changes of vlan's attribute and store 
  1. listener: linsten vlan's change and add & update network data
  2. RPC: get network-data
  update: ignore,directly use websocker read
 (https://docs.opendaylight.org/projects/controller/en/latest/dev-guide.html#opendaylight-controller-md-sal-restconf) websocket