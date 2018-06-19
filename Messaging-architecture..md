Every 5 minutes, peer send full ping message:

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
    peerlist: [...](peers) ,
    niplist: ["MYIP_1", "MYIP_2", "MYIPv6", "MYDNS"]
},
message: {
    mtype: "PeerPing",
    mlength: 0,
    mbody: null
}
}
```