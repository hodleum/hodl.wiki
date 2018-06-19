We are using [JSON5](https://json5.org) to construct our messages.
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
    mlength: 0,
    mbody: null
}
```
`protocol` - structure, contains:
 
* `name` - string, protocol name

* `version` - string, version of protocol
 
`client_details` - structure, contains:

* `csys` - string, name of user OS

* `ctype` - string, can be `desktop`, `mobile`, `IoT`, `Other`

`message` - structure, contains:

* `mtype` - string, type of message

* `mlength` - string, length in bytes of `mbody`

* `mbody` - null or bytes, body of message