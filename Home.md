```
{ "type": "vm.list"
  "sender": "system",
  "payload": { }
}
```

## Types

### VM
* vm.list
* vm.add
```
{ "type":"vm.add",
  "payload": {"name":"dump",
              "url":"https://gist.github.com/donpdonp/991537c4294489ea61d2"
  }
}
```

### IRC
* irc.connect
```
{"type":"irc.connect","server":"irc.freenode.net","nick":"zrobo"}
```
* irc.join
```
{"type":"irc.join","network":"freenode","channel":"#zrobo"}
```
* irc.privmsg
```
 {"type":"irc.privmsg","network":"freenode","nick":"onewheelskyward","channel":"
#pdxbots","message":"!ansiintensity"}
```
