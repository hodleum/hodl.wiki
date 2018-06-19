We are using [JSON5](https://json5.org) to construct our messages.
Example:
```javascript
{ 
protocol: {
    name: "HODL",
    version: "v0.1-alpha",
    elemlist: ["protocol", "client_details", "network", "message"]
},
client_details: {
    csys : "Ubuntu_16.04",
    ctype: "desktop"
},
network: {
    peerlist: ["127.0.0.1", "123.123.0.132", "192.23.234.1", "cp1.dns-also-work.com", "anotherport.com:7121", "2001:0db8:11a3:09d7:1f34:8a2e:07a0:765d"],
    niplist: ["MYIP_1", "MYIP_2", "MYIPv6", "MYDNS"]
},
message: {
    mtype: "PeerPing",
    mlength: 0,
    mbody: null
}
}
```
`protocol` - structure, contains:
 
* `name` - string, protocol name

* `version` - string, version of protocol

* `elemlist` - list, each element defines available structures of this message.
 
`client_details` - structure, contains:

* `csys` - string, name of user OS

* `ctype` - string, can be `desktop`, `mobile`, `IoT`, `Other`


`network` - structure, contains:

* `peerlist` - list of peer IPs, each element is string, more about peer system [here](Peer-Structure)

* `niplist` - list of user IPs, each element is string


`message` - structure, contains:

* `mtype` - string, type of message

* `mlength` - string, length in bytes of `mbody`

* `mbody` - null or bytes, body of message