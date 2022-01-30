we use mininet offical mirror to work

https://pipe.ccm.ink/archives/wireshark
1. set a newnetwork card of VM as ***host-only***
2. install ***Xshell*** and ***VcXsrv*** for windows
3. open VcXsrv
4. open mininet

username:mininet
password:mininet

5. open Xshell
create a new session -> choose SSH - tunnel -enable X DISPLAY -> connection - host: IP of mininet

6. wireshark and miniedit
- wireshark: `$ wireshark`,then you can see wireshark GUI in VcXsrv

***tipps***    

we can also open wireshark in virtual host of mininet to monitor the network flow

- miniedit: 
```
$ cd mininet/mininet/examples
$ sudo -E python miniedit.py
```
open mininet interface
about miniedit please google  

***tipps***  

in Edit - preferences,please choose Start CLI and only choose OpenFlow 1.0, otherwise you cannot ping host(do not choose OpenFlow 1.3 currently)

right click contoller, choose Controller Type - Remote Controller and IP Address is the Opendaylight host

