<img src=https://user-images.githubusercontent.com/1423657/58752485-dd646c00-84af-11e9-94e9-c18529103638.png width=220>

# node-webshark
webShark for NodeJS


Development Guide & Quick Reference

## sharkd
### Commands
The following examples extracted from [tests](https://github.com/wireshark/wireshark/blob/master/test/suite_sharkd.py) illustrate the baseline `sharkd` JSON API usage

#### Status
This command should be executed to retrieve the results of any operation.
```json
 {"req": "status"}
```
###### Example Output
```json
{"frames": 0, "duration": 0.0}
```


-----
#### Load PCAP
```
{"req": "load", "file": capture_file('dhcp.pcap')}
```
###### Example
```json
{"req": "status"},
 {"frames": 4, "duration": 0.070345000,"filename": "dhcp.pcap", "filesize": 1400}
```


-----
#### Analyse
```json
 {"req": "analyse"}
```
###### Example
```json
 {"frames": 4, "protocols": ["frame", "eth", "ethertype", "ip", "udp",
                                        "dhcp"], "first": 1102274184.317452908, "last": 1102274184.387798071}
```


-----
#### Check
```json
 {"req": "check"}
```
###### Example
```json
{"req": "check", "filter": "ip", "field": "ip"}
```
```json
{"err": 0, "filter": "ok", "field": "ok"}
```


-----
#### Complete
```json
{"req": "complete"}
```
###### Example
```json
{"req": "complete", "field": "frame.le"}
```
```json
{"req": "complete", "pref": "tcp."}
```


-----
#### Frames
```json
{"req": "frames"}
```


-----
#### Tap
```json
{"req": "tap"}
```
###### Example
```json
{"req": "tap", "tap0": "conv:Ethernet", "tap1": "endpt:TCP"}
```
-----

#### Follow
```json
{"req": "follow", "follow": "UDP", "filter": "frame.number==1"}
```

-----
#### IOGraph
```json
 {"req": "iograph"}
```
###### Example
```json
 {"req": "iograph", "graph0": "max:udp.length", "filter0": "udp.length"}
```
```json
{"req": "iograph", "graph0": "packets", "graph1": "bytes"},
```

-----
#### Intervals
```json
{"req": "intervals"}
```
###### Example
```json
{"req": "intervals", "interval": 1},
{"req": "intervals", "filter": "frame.number <= 2"}
```

-----
#### Frame
```json
{"req": "frame", "frame": 2}
```

-----
#### Frame + Protocol
```json
{"req": "frame", "frame": 2, "proto": True}
```

-----
#### Comment
```json
{"req": "setcomment", "frame": 99999, "comment": "meh\nbaz"}
```


-----
#### SetConf
```json
{"req": "setconf", "name": "tcp.check_checksum", "value": "TRUE"}
```


-----
#### DumpConf
```json
{"req": "dumpconf"}
```


-----
#### Download
###### Secrets
```json
 {"req": "download", "token": "ssl-secrets"}
```


-----
#### Bye
```json
 {"req": "bye"}
```

