<img src=https://user-images.githubusercontent.com/1423657/58752485-dd646c00-84af-11e9-94e9-c18529103638.png width=220>

# node-webshark
webShark for NodeJS


Development Guide & Quick Reference

## sharkd
### Commands
The following examples illustrate the `sharkd` JSON API usage

#### Status
```
 {"req": "status"}
```
###### Example
```
{"frames": 0, "duration": 0.0},
```


-----
#### Load PCAP
```
{"req": "load", "file": capture_file('dhcp.pcap')}
```
###### Example
```
 {"frames": 4, "duration": 0.070345000,
                "filename": "dhcp.pcap", "filesize": 1400}
```


-----
#### Analyse
```
 {"req": "analyse"}
```
###### Example
```
 {"frames": 4, "protocols": ["frame", "eth", "ethertype", "ip", "udp",
                                        "dhcp"], "first": 1102274184.317452908, "last": 1102274184.387798071}
```


-----
#### Check
```
 {"req": "check"}
```
###### Example
```
{"req": "check", "filter": "ip", "field": "ip"}
```
```
{"err": 0, "filter": "ok", "field": "ok"}
```


-----
#### Complete
```
{"req": "complete"}
```
###### Example
```
{"req": "complete", "field": "frame.le"}
```
```
{"req": "complete", "pref": "tcp."}
```


-----
#### Frames
```
{"req": "frames"}
```


-----
#### Tap
```
{"req": "tap"}
```
###### Example
```
{"req": "tap", "tap0": "conv:Ethernet", "tap1": "endpt:TCP"}
```
-----

#### Follow
```
{"req": "follow", "follow": "UDP", "filter": "frame.number==1"}
```

-----
#### IOGraph
```
 {"req": "iograph"}
```
###### Example
```
 {"req": "iograph", "graph0": "max:udp.length", "filter0": "udp.length"}
```
```
{"req": "iograph", "graph0": "packets", "graph1": "bytes"},
```

-----
#### Intervals
```
{"req": "intervals"}
```
###### Example
```
{"req": "intervals", "interval": 1},
{"req": "intervals", "filter": "frame.number <= 2"}
```

-----
#### Frame
```
{"req": "frame", "frame": 2}
```

-----
#### Frame + Protocol
```
{"req": "frame", "frame": 2, "proto": True}
```

-----
#### Comment
```
{"req": "setcomment", "frame": 99999, "comment": "meh\nbaz"}
```


-----
#### SetConf
```
{"req": "setconf", "name": "tcp.check_checksum", "value": "TRUE"}
```


-----
#### DumpConf
```
{"req": "dumpconf"}
```


-----
#### Download
###### Secrets
```
 {"req": "download", "token": "ssl-secrets"}
```


-----
#### Bye
```
 {"req": "bye"}
```

