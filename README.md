# Network Traffic Analysis and Anomaly Detection Using Wireshark

## Project Overview

This cybersecurity project focuses on capturing, monitoring,
and analyzing real-world network traffic using Wireshark.

The project involved analyzing over 750,000 network packets
to understand network communication, identify traffic patterns,
investigate network anomalies, and generate a technical report.

## Project Objectives

- Capture and analyze real-world network traffic.
- Understand network protocols and communication.
- Identify and investigate network anomalies.
- Analyze protocol distribution and network endpoints.
- Visualize network traffic patterns.
- Convert raw packet data into meaningful technical insights.

## Tools and Technologies

- Wireshark
- Windows 11
- TCP/IP
- DNS
- HTTP and HTTPS
- TLS
- ICMP
- CSV datasets
- Network packet analysis

## Dataset Overview

| Metric | Result |
|---|---:|
| Baseline Capture | 500 packets |
| Active Traffic Capture | 750,622 packets |
| Total Active Traffic Volume | 870.42 MB |
| Capture Duration | 98.7 minutes |
| IPv4 Endpoints | 380 |
| TCP Packets | 726,077 |
| UDP Packets | 23,284 |

## Project Methodology

1. Network interface selection and packet capture.
2. Baseline and active network traffic collection.
3. Network protocol identification and analysis.
4. TCP three-way handshake analysis.
5. DNS query and response analysis.
6. HTTP request and response analysis.
7. TLS handshake analysis.
8. Network anomaly detection using display filters.
9. Protocol hierarchy analysis.
10. IPv4 endpoint analysis.
11. Network traffic visualization using I/O graphs.
12. Technical report preparation.

## Protocol Analysis

| Protocol | Packet Count |
|---|---:|
| TCP | 726,077 |
| UDP | 23,284 |
| TLS | 184,319 |
| QUIC | 19,253 |
| DNS | 2,645 |
| ARP | 616 |
| ICMP | 89 |
| HTTP | 73 |

TCP accounted for approximately 96.73% of captured
packets, while TLS accounted for approximately 93.6%
of captured bytes.

Protocol hierarchy categories may overlap because
application protocols operate over transport protocols.

## Network Anomaly Detection

Wireshark Expert Information and display filters
were used to investigate network anomalies.

| Observed Event | Count |
|---|---:|
| TCP Duplicate ACK | 123,201 |
| Suspected Out-of-Order Segments | 25,239 |
| Suspected TCP Retransmissions | 4,989 |
| Fast Retransmissions | 3,297 |
| Previous Segments Not Captured | 3,007 |
| TCP Reset Events | 266 |
| Unanswered Unicast DNS Queries | 98 |
| TCP Zero Window Events | 6 |

These observations may indicate network performance
issues, packet reordering, retransmission behavior,
or capture-related artifacts.

They do not independently confirm malicious activity
or a cybersecurity attack.

## Wireshark Display Filters Used

| Filter | Purpose |
|---|---|
| tcp | TCP traffic analysis |
| udp | UDP traffic analysis |
| dns | DNS communication |
| http | HTTP traffic analysis |
| tls | TLS communication |
| icmp | Network connectivity analysis |
| tcp.analysis.retransmission | TCP retransmissions |
| tcp.analysis.duplicate_ack | Duplicate acknowledgments |
| tcp.analysis.out_of_order | Out-of-order segments |
| tcp.analysis.lost_segment | Missing segment indicators |
| tcp.flags.reset == 1 | TCP connection resets |
| tcp.analysis.flags | TCP analysis events |
## Network Traffic Visualizations

### Protocol Hierarchy Analysis

The protocol hierarchy illustrates the distribution of
network protocols across 750,622 captured packets.

![Protocol Hierarchy Analysis](screenshots/19_Protocol_Hierarchy.png)

### Network Traffic I/O Graph

The I/O graph visualizes packet transmission rates,
traffic spikes, and TCP analysis events throughout
the approximately 98.7-minute capture period.

![Network Traffic IO Graph](screenshots/22_Network_Traffic_IO_Graph.png)

The visualization highlights variations in network
activity and helps identify periods that may require
further investigation.

---
## Key Findings

- TCP was the dominant transport protocol.
- TLS represented the majority of captured bytes.
- Traffic activity varied significantly during the capture.
- Multiple TCP retransmission and duplicate ACK events
  were observed.
- Endpoint analysis revealed uneven traffic distribution.
- I/O graphs helped identify periods of high network activity.

## Security Recommendations

- Continuously monitor unusual network traffic patterns.
- Investigate excessive retransmissions and connection resets.
- Monitor DNS communication for suspicious behavior.
- Encourage encrypted communication using TLS.
- Maintain regular network monitoring and logging.
- Correlate packet-level observations with security logs
  before classifying events as threats.

## Project Report

The complete technical report includes the methodology,
statistical findings, visualizations, security recommendations,
and analysis limitations.

[View Final Project Report](reports/Network_Traffic_Analysis_Report.pdf)

## Skills Demonstrated

- Network Traffic Analysis
- Packet Capture and Inspection
- Network Protocol Analysis
- Network Troubleshooting
- Anomaly Detection
- Cybersecurity Monitoring
- Data Interpretation
- Technical Documentation
- Security Reporting

## Privacy and Limitations

Raw packet capture files are intentionally excluded from
this public repository to protect network privacy.

Observed anomalies are not necessarily confirmed security
incidents. Capture limitations, network interface offloading,
and normal network behavior may influence the results.

## Conclusion

This project demonstrates practical experience in network
traffic monitoring, protocol analysis, anomaly investigation,
and cybersecurity reporting using Wireshark.

## Author

**Niharika Kumari**
B.Tech - Computer Science and Engineering

Cybersecurity | Networking | Network Security
