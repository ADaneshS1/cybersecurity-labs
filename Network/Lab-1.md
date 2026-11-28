# Lab 01: ICMP Packet Analysis (`ping 8.8.8.8`)

Tools: terminal, wireshark

## Steps:

1. Open wireshark and start capture packets on the active network interface (`eth0`)
2. Execute `ping 8.8.8.8` on the terminal
3. Stop the capture, add `icmp` display filter, and inspect the request-reply packet pair

## Packet Details

### Packet #1: Echo (ping) request

`1 0.000000000 10.0.2.3 8.8.8.8 ICMP 98 Echo (ping) request id=0x5498, seq=27/6912, ttl=64 (reply in 2)`

- Protocol: ICMP
- MAC Address:
  - Source: PCSSystemtec_c3:fb:76 (08:00:27:c3:fb:76)
  - Destination: 52:54:00:12:35:00 (52:54:00:12:35:00)
- IPv4:
  - Source: 10.0.2.3
  - Destination: 8.8.8.8
- TTL: 64

### Packet #2: Echo (ping) reply

`2 0.039700225 8.8.8.8 10.0.2.3 ICMP 98 Echo (ping) reply id=0x5498, seq=27/6912, ttl=64 (request in 1)`

- Protocol: ICMP
- MAC Address:
  - Source: 52:54:00:12:35:00 (52:54:00:12:35:00)
  - Destination: PCSSystemtec_c3:fb:76 (08:00:27:c3:fb:76)
- IPv4:
  - Source: 8.8.8.8
  - Destination: 10.0.2.3
- TTL: 64

## Screenshot

![Wireshark ICMP](./Pictures/Screenshot-packet-1-request.png)
Packet #1

![Wireshark ICMP](./Pictures/Screenshot-packet-2-reply.png)
Packet #2

## Summary

Succesfully captured and inspect the request and reply packets from running `ping 8.8.8.8` and confirming a working two-way connection.
