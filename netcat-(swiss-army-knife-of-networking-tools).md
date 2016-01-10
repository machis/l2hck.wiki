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

`netcat -z -v host 1-1000`