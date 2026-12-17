# Cyber Security Internship - Task 5

## Capture and Analyze Network Traffic Using Wireshark

### Objective
Capture live network traffic on Windows 11 and identify at least three protocols using Wireshark display filters.

### Tool
- Wireshark

### Work performed
1. Captured network packets on an active network interface.
2. Examined packets using the display filters `dns`, `tls`, and `tcp`.
3. Inspected source/destination addresses, packet length, protocol, and packet details.
4. Documented noteworthy packets and saved screenshots as evidence.

### Observations from screenshots
- **Total capture:** 149 packets shown in the Wireshark status bar.
- **DNS filter (`dns`):** 6 displayed packets, including HTTPS, A, and AAAA queries and responses for `cr.m365copilotapp.svc.cloud.microsoft`.
- **TLS filter (`tls`):** 15 displayed packets, including TLSv1.2 Application Data on TCP port 443.
- **TCP filter (`tcp`):** 88 displayed packets, including ACK traffic and RST, ACK packets.

The counts above are **display-filter matches**, not mutually exclusive protocol totals: TLS packets also use TCP.

### Files
- `packet_analysis_report.md` - findings and explanations
- `screenshots/dns_capture.png` - DNS filter
- `screenshots/tls_capture.png` - TLS filter
- `screenshots/tcp_capture.png` - TCP filter
- `wireshark.pcapng` - original capture, to be included after local review for sensitive data

### Conclusion
The capture demonstrated DNS name resolution, encrypted TLS application traffic, and TCP transport behavior. The screenshots alone do not prove that any traffic is malicious.

### Privacy note
Packet captures can contain private addresses, device metadata, and unencrypted data. Review the capture before publishing a repository as public.
