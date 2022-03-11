Demo Topology:
![SCS_SDN_Demo_Setup.png](https://s2.loli.net/2022/03/11/9qhzDX3NaK8ibCL.png)

# Prerequisite
- Successfully connected to VPN
- Connected to VM0 by `$ ssh admin@192.168.124.111`
- we use `tmux` to ensure that the background program will not be closed due to SSH disconnection

# Test flow
- Create flow to ODL Controller:

## submit first HTTP PUT request using Postman to the ODL controller:  

**Use URL**: http://192.168.124.111:8181/restconf/config/opendaylight-inventory:nodes/node/openflow:1/table/0/flow/1  
**Method**: PUT  
**Content Type**: application/xml  
**Authorization**: Basic Auth (username/password : admin/admin)  

```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<flow xmlns="urn:opendaylight:flow:inventory">
    <priority>10</priority>
    <flow-name>F1</flow-name>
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
                <meter-id>5</meter-id>
            </meter>
        </instruction>
    </instructions>
</flow>
```