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
    peerlist: ... ,
    niplist: ["MYIP_1", "MYIP_2", "MYIPv6", "MYDNS"]
},
message: {
    mtype: "PeerPing",
    mlength: 0,
    encoding: "base64" //can be base64, unicode, b+gzip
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