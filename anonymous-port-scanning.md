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

Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 127.0.0.1:9050          0.0.0.0:*               LISTEN      4827/tor
```

Tor maintains encrypted links to the tor network and through the tor network. The data is sent unencrypted from the tor exit node unless the application itself uses encryption.

**proxychains:**

Default configuration is already set to use tor:
```
locate proxychains.conf
/etc/proxychains.conf
cat /etc/proxychains.conf
# defaults set to "tor"
socks4 	127.0.0.1 9050
```