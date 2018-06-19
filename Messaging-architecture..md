Every 5 minutes, peer send full [ping message](JSON-Protocol-Description):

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
    peerlist: ...,
    niplist:  ...
},
message: {
    mtype: "PeerPing",
    mlength: 0,
    mbody: null
}
}
```
Every not-ping message looks like:

```javascript
{ 
protocol: {
    name: "HODL_S",
    version: "v0.1-alpha",
    elemlist: ["protocol", "message"]
},

message: {
    mtype: "BlockchainRequest",
    mlength: 0,
    mbody: <Message>
}
}
```

Every message, can be compressed by gzip:


```javascript
{ 
protocol: {
    name: "HODL_S",
    version: "v0.1-alpha",
    elemlist: ["protocol", "message"]
},

message: {
    mtype: "SomethingLikeTorrent",
    mcompression: "gzip",
    mlength: 121312210, //Note, that this size after compression!
    mbody: <Message>
}
}
```