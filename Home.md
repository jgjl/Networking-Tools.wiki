Welcome to the Networking-Tools wiki!


# Open vSwitch

## Check what OVS does to a packet

`ovs-appctl ofproto/trace br0 in_port=1,dl_dst=01:80:c2:00:00:05`
Details here: [Open vSwitch Advanced Features Tutorial](http://git.openvswitch.org/cgi-bin/gitweb.cgi?p=openvswitch;a=blob_plain;f=tutorial/Tutorial;hb=HEAD)

## Show mac forwarding table

Equivalent to `show mac address-table` on Cisco devices:
`ovs-appctl fdb/show br0`