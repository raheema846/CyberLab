# ICMP, Ping and Traceroute

## 1. ICMP
ICMP stands for Internet Control Message Protocol.
It carries network diagnostic and control messages.

## 2. Ping
Ping tests whether a destination responds to ICMP Echo Requests.

Command:
ping -c 4 8.8.8.8

- -c 4 sends four requests.
- 8.8.8.8 is a public DNS server IP address.
- RTT is the round-trip time.
- Packet loss shows the percentage of packets that received no reply.

## 3. Gateway Test
Command:
ping -c 4 10.0.2.2

Result: Four replies received with 0% packet loss.
Average RTT: 0.517 ms.

## 4. Traceroute
Traceroute helps discover responding network hops toward a destination.

Command:
traceroute 8.8.8.8

Observation:
- Hop 1 responded at 10.0.2.2.
- Later hops showed * * *.
- A timeout does not necessarily mean the network is broken.

## 5. Public IP Ping Results
Destination: 8.8.8.8
Packets transmitted: 4
Packets received: 4
Packet loss: 0%
Average RTT: 197.241 ms.

## 6. Cybersecurity Relevance
- Troubleshooting connectivity
- Investigating network delays
- Understanding routing paths
- Identifying possible filtering of diagnostic traffic

## 7. Important Commands
ping -c 4 8.8.8.8
ping -c 4 10.0.2.2
traceroute 8.8.8.8
