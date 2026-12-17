# Task 5 - Network Traffic Analysis Report

## 1. Objective
Capture and analyze network traffic using Wireshark; identify at least three protocols and describe packet behavior.

## 2. Environment and evidence
- **Operating system:** Windows 11
- **Analysis tool:** Wireshark
- **Capture file name visible in screenshots:** `wireshark.pcapng`
- **Captured packets visible in status bar:** 149
- **Evidence:** screenshots of filters `dns`, `tls`, and `tcp`

This report analyzes the supplied screenshots. The complete `.pcapng` capture was not supplied for independent packet-by-packet verification.

## 3. Protocol analysis

### 3.1 DNS (Domain Name System)
**Display filter:** `dns`  
**Displayed packets:** 6 (4.0% of the 149-packet capture)

The screenshot shows DNS queries of type HTTPS, A, and AAAA for `cr.m365copilotapp.svc.cloud.microsoft`, followed by corresponding responses. DNS helps clients retrieve information needed to connect to services. The packet details show UDP with **destination port 53** for a query. The screenshot also shows traffic using IPv6 addresses.

**Observation:** Name resolution is visible. The queries alone do not establish which executable initiated them or indicate a threat.

### 3.2 TLS (Transport Layer Security)
**Display filter:** `tls`  
**Displayed packets:** 15 (10.1%)

The screenshot labels packets as **TLSv1.2 Application Data**. The selected frame shows **TCP source port 15816 to destination port 443**, with an IPv6 source and destination. TLS protects application data in transit; this screenshot does not reveal its encrypted contents.

**Observation:** Encrypted application traffic is present. TLS visibility alone cannot prove the destination is trustworthy or identify the application generating the traffic.

### 3.3 TCP (Transmission Control Protocol)
**Display filter:** `tcp`  
**Displayed packets:** 88 (59.1%)

The screenshot shows TCP acknowledgment packets (`ACK`) and several connection reset acknowledgments (`RST, ACK`), alongside TLS application data carried over TCP. ACK indicates acknowledgment behavior; RST indicates a connection is being reset. A reset is not automatically a security incident.

**Observation:** TCP provides the underlying transport for some of the captured traffic, including TLS connections to port 443.

## 4. Packet examples

| Example | Evidence observed | Interpretation |
| --- | --- | --- |
| DNS query | `HTTPS cr.m365copilotapp.svc.cloud.microsoft`; UDP destination port 53 | Service-name lookup or related DNS metadata request |
| DNS responses | HTTPS, A, and AAAA responses | DNS replies to queries |
| TLS packet | `TLSv1.2 Application Data`; TCP 15816 -> 443 | Encrypted application data in a TCP connection |
| TCP acknowledgment | TCP `[ACK]` in packet list | Acknowledgment within a TCP connection |
| TCP reset | TCP `[RST, ACK]` in packet list | A connection reset/termination event |

## 5. Summary and limitations
- Three protocol categories were examined: **DNS, TLS, and TCP**.
- Display-filter totals overlap; the numbers **must not** be added to obtain a total packet count.
- The screenshots show no conclusive evidence of malicious activity, but this does **not** establish that all traffic is benign.
- Process attribution, full-session review, and security conclusions require more evidence, such as the complete capture and host-side connection logs.

## 6. Conclusion
Using Wireshark, the capture demonstrated name-resolution activity, encrypted TLS traffic, and TCP acknowledgment/reset behavior. Filtering helped isolate different packet types and interpret packet fields. This completes the protocol-identification and screenshot-analysis portion of the internship task; the original capture file should also be included in the submission, subject to a privacy review.
