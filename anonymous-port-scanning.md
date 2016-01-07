# Anonymous Port Scanning

**Install:**

```
apt-get install tor
apt-get install proxychains
apt-get install nmap
```

**Start Tor Service:**

```
service tor start
netstat -tulnp
t ... tcp
u ... udp
l ... listen
n ... numeric
p ... programs
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 127.0.0.1:9050          0.0.0.0:*               LISTEN      4827/tor
```