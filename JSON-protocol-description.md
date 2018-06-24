We are using [JSON5](https://json5.org) to construct our messages.
It is first message in HSock
Example:
```javascript
{ 
protocol: {
    name: "HODL",
    version: "v0.1-alpha",
    elemlist: ["protocol", "client_details", "message"]
},
client_details: {
    csys : "Ubuntu_16.04",
    ctype: "desktop"
},
peers: "<value of str(peers)>",
pubkeys: ["sender's pubkey #1", "sender's pubkey #2"]
message: {
    type: "sync",
    encoding: "json", //can be base64, json, unicode, b+gzip
    body: {
    request: "getblock:14:200"
    }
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

`pubkeys` - list, each element is public key

`message` - structure, contains:

* `type` - string, type of message

* `body` - null or bytes, body of message