we use mininet offical mirror to work


1. set 2.net card of VM,connection ***NAT***
2. do this to fix wireshark error
https://superuser.com/questions/1189139/wireshark-failed-to-get-the-current-screen-resources

test if wireshark ok now

then set net card to ***host-only***
3.install ***Xming*** and ***Putty*** for windows

VcXsrv

4.open VM, Xming, Putty  
in Putty, choose SSH - X11 - Enable X11 forwarding, choose Session - input IP address of mininet
```
$ xterm
$ cd mininet/mininet/examples
$ sudo -E python miniedit.py
```
open mininet interface

改用vcxsrv代替Xming