# mastering tcpdump

[tcpdump priner](https://danielmiessler.com/study/tcpdump/)

first steps

```
netcat -l 12345
netcat localhost 12345

# tcpdump -nSA -i lo port 12345

23:00:05.403759 IP 127.0.0.1.44631 > 127.0.0.1.12345: Flags [P.], seq 3254926702:3254926714, ack 1700313544, win 342, options [nop,nop,TS val 1399746 ecr 1375698], length 12
E..@..@.@.G..........W09..=neX.....V.4.....
..[.....hello world

23:00:05.403816 IP 127.0.0.1.12345 > 127.0.0.1.44631: Flags [.], ack 3254926714, win 342, options [nop,nop,TS val 1399747 ecr 1399746], length 0
E..4p]@.@..d........09.WeX....=z...V.(.....
..[...[.
```

get only the payload

```
# tcpflow -DC -i lo

0000: 7965 730a  yes.

0000: 6974 2077 6f72 6b73 0a it works.
```

first step open server socket with netcat
send raw packets to connect to socket and send some data