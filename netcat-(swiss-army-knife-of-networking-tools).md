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

## Send data through netcat

### Send file

server:
```
netcat -l 12345 > text.txt
```
client:
```
netcat hck 12345 < text.txt
```

### Send directory

server:
```
netcat -l 12345 | tar xzvf -
```
The ending dash (-) means that tar will operate on standard input.

client:
```
tar -czf - dir | netcat host 12345
```
This time the dash (-) means that tar should write the output to standard output which is piped to netcat.

We could also use dd to image a whole disk through netcat.

