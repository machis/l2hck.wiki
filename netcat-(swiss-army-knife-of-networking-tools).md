# Netcat (netcat/nc)

## Basic usage

By default, netcat initiates a TCP connection:

`netcat [options] host port`

Sending a UDP packet:

`netcat -u host port`

Define port range:

`netcat host startport-endport`

## Netcat as port scanner

`-z` ... scan for open port

```
netcat -z -v 216.58.198.206 80
Connection to 216.58.198.206 80 port [tcp/http] succeeded!
```

## Communicate through netcat

server:
```
netcat -l 12345
```
client:
```
netcat locahlost 12345
```

## Send files through netcat

server:
```
netcat -l 12345 > text.txt
```
client:
```
netcat hck 12345 < text.txt
```