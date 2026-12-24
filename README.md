# Wireshark Network Traffic Analysis & Troubleshooting Lab

## Overview
A hands-on network analysis lab performed on Windows 11 using Wireshark and Npcap. Captured and inspected local client traffic, compared encrypted and unencrypted communication, and investigated an actual IPv4 connectivity issue.

## Technologies
- Wireshark, Npcap, Windows 11, PowerShell, curl
- IPv4, IPv6, DNS, TCP, UDP, TLS 1.3, HTTP, ICMP, ARP

## Implementation and evidence

| Analysis | Display filter | Observed result |
|---|---|---|
| DNS resolution | `dns` | Observed A and AAAA queries and responses for example.com |
| TCP handshake | `tcp.port == 63003 && tcp.port == 443` | Observed SYN, SYN-ACK and ACK on a successful IPv6 connection |
| HTTPS / TLS | `tls && tcp.port == 63003` | Observed TLS 1.3 Client Hello, Server Hello and encrypted application data |
| HTTP | `http` | Observed GET / HTTP/1.1 and HTTP/1.1 200 OK |
| Connectivity | `icmp` | 8 external IPv4 echo requests without observed replies; 4 local gateway requests and 4 replies |
| Protocol hierarchy | No display filter | Reviewed 3,323 captured frames and layered protocol distribution |

## Protocol statistics
The hierarchy included 2,359 TCP packets, 695 UDP packets, 668 TLS packets, 214 DNS packets, 210 ARP packets and 17 IPv4 ICMP packets across the displayed protocol branches. Protocol totals overlap because packets contain multiple layers.

## Troubleshooting case study
- Confirmed local gateway reachability with 4/4 ping replies and 0% packet loss.
- Observed unanswered external IPv4 echo requests, TCP retransmissions and an ICMP network-unreachable message.
- Confirmed DNS resolution for GitHub; IPv4 HTTPS connections to GitHub and Google timed out.
- Compared IPv4 and IPv6 connections using curl; Google returned HTTP 200 over IPv6.
- Identified a likely IPv4-specific connectivity problem; the precise root cause was not established. Connectivity later resumed.

## Skills demonstrated
Packet filtering and inspection, protocol analysis, TCP/IP troubleshooting, DNS resolution, TLS awareness, network monitoring, and evidence-based problem isolation.

## Privacy
Captured traffic only for educational troubleshooting on my own computer. Raw packet captures are kept private because they may contain personal network identifiers or session data. Public evidence should use redacted screenshots only.

## Author
Nicholas Davis — Information Technology Student, Florida A&M University | Class of 2029

[Portfolio](https://nicholas4916.github.io/) | [LinkedIn](https://www.linkedin.com/in/nicholas-davis3/)
