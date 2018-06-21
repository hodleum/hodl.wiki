Every 5 minutes, peer send full [ping message](JSON-Protocol-Description):

```javascript
{ 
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
    encoding: "base64",
    mlength: 0,
    mbody: null
}
}
```
Every not-ping message looks like:

```javascript
{ 
message: {
    mtype: "BlockchainRequest",
    encoding: "base64"
    mlength: 0,
    mbody: <Message>
}
}
```

Every message, can be compressed by gzip:


```javascript
{ 
message: {
    mtype: "SomethingLikeTorrent",
    mcompression: "gzip",
    mlength: 121312210, //Note, that this size after compression!
    mbody: <Message>
}
}
```