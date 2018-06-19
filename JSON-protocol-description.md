We are using [JSON5](json5.org) to construct our messages.
Example:
```javascript
{ 
protocol: {
    name: "HODL",
    version: "v0.1-alpha"
},
client_details: {
    csys: "Ubuntu_16.04",
    ctype: "desktop"
},
message: {
    mtype: "PeerPing",
    mlength: 4096,
    mbody: null
}
```